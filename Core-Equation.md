from dataclasses import dataclass, field
from typing import Callable, List
import numpy as np


@dataclass
class ScaleThresholds:
    """Thresholds that detect when coarse scale separation breaks down."""
    max_gradient: float = 0.35       # Steep spatial gradient across adjacent cells
    max_local_variance: float = 0.08 # High sub-grid fluctuation relative to coarse block
    max_boundary_flux: float = 0.50  # Strong flux jump across domain boundary


@dataclass
class EngineDiagnostics:
    """Record of coupling and breakdown checks at each time step."""
    step: int
    max_gradient: float
    max_subgrid_variance: float
    boundary_flux: float
    breakdown_triggered: bool
    reasons: List[str] = field(default_factory=list)


class MultiScaleCouplingEngine:
    """
    Evolves a 1D field across two coupled scales:
      - Fine scale (sigma_1): high-resolution discrete cells (length N_fine).
      - Coarse scale (sigma_2): block-averaged cells of factor `block_size`.

    Includes boundary flux coupling at left/right domain edges and explicit
    scale-breakdown checks when steep gradients, high local variance, or strong
    boundary fluxes violate scale separation.
    """

    def __init__(
        self,
        fine_state: np.ndarray,
        block_size: int = 4,
        fine_diffusivity: float = 0.15,
        coarse_diffusivity: float = 0.25,
        coupling_strength: float = 0.30,
        boundary_inflow: float = 0.0,
        thresholds: ScaleThresholds | None = None,
    ) -> None:
        if fine_state.ndim != 1:
            raise ValueError("fine_state must be a 1D NumPy array.")
        if block_size < 1 or fine_state.size % block_size != 0:
            raise ValueError("fine_state length must be divisible by block_size.")

        self.fine = fine_state.astype(float).copy()
        self.block_size = block_size
        self.n_coarse = self.fine.size // block_size
        self.fine_diffusivity = fine_diffusivity
        self.coarse_diffusivity = coarse_diffusivity
        self.coupling_strength = coupling_strength
        self.boundary_inflow = boundary_inflow
        self.thresholds = thresholds or ScaleThresholds()
        self.step_count = 0
        self.history: List[EngineDiagnostics] = []

    def coarse_grain(self, state: np.ndarray | None = None) -> np.ndarray:
        """Projection operator Pi: sigma_1 -> sigma_2 via block averaging."""
        target = self.fine if state is None else state
        return target.reshape(self.n_coarse, self.block_size).mean(axis=1)

    def lift_to_fine(self, coarse_state: np.ndarray) -> np.ndarray:
        """Piecewise-constant lifting operator L: sigma_2 -> sigma_1."""
        return np.repeat(coarse_state, self.block_size)

    def _compute_boundary_flux(self, state: np.ndarray) -> float:
        """Measures net flux magnitude across left and right domain boundaries."""
        left_flux = abs(state[0] - self.boundary_inflow)
        right_flux = abs(state[-1] - state[-2]) if state.size > 1 else 0.0
        return float(max(left_flux, right_flux))

    def _compute_subgrid_variance(self, fine_state: np.ndarray, coarse_state: np.ndarray) -> float:
        """Measures variance of fine cells around their coarse block mean."""
        lifted = self.lift_to_fine(coarse_state)
        residuals = fine_state - lifted
        blocks = residuals.reshape(self.n_coarse, self.block_size)
        return float(np.mean(np.var(blocks, axis=1)))

    def check_scale_breakdown(self, fine_state: np.ndarray, coarse_state: np.ndarray) -> EngineDiagnostics:
        """Evaluates whether scale separation remains valid or breaks down."""
        max_grad = float(np.max(np.abs(np.diff(coarse_state)))) if coarse_state.size > 1 else 0.0
        subgrid_var = self._compute_subgrid_variance(fine_state, coarse_state)
        bnd_flux = self._compute_boundary_flux(fine_state)

        reasons: List[str] = []
        if max_grad > self.thresholds.max_gradient:
            reasons.append(f"coarse gradient {max_grad:.3f} > {self.thresholds.max_gradient:.3f}")
        if subgrid_var > self.thresholds.max_local_variance:
            reasons.append(f"subgrid variance {subgrid_var:.3f} > {self.thresholds.max_local_variance:.3f}")
        if bnd_flux > self.thresholds.max_boundary_flux:
            reasons.append(f"boundary flux {bnd_flux:.3f} > {self.thresholds.max_boundary_flux:.3f}")

        return EngineDiagnostics(
            step=self.step_count,
            max_gradient=max_grad,
            max_subgrid_variance=subgrid_var,
            boundary_flux=bnd_flux,
            breakdown_triggered=bool(reasons),
            reasons=reasons,
        )

    @staticmethod
    def _laplacian_1d(arr: np.ndarray) -> np.ndarray:
        """Discrete 1D Laplacian with zero-flux interior interior-padded edges."""
        if arr.size < 3:
            return np.zeros_like(arr)
        padded = np.pad(arr, pad_width=1, mode="edge")
        return padded[:-2] - 2.0 * padded[1:-1] + padded[2:]

    def step(
        self,
        dt: float = 0.1,
        on_breakdown: Callable[[EngineDiagnostics], None] | None = None,
    ) -> EngineDiagnostics:
        """
        Advances both scales by one time step `dt`:
          1. Computes coarse field via Pi(fine).
          2. Evolves coarse diffusion and fine local diffusion.
          3. Applies boundary coupling at domain edges and inter-scale relaxation.
          4. Runs scale-breakdown check and records diagnostics.
        """
        self.step_count += 1
        coarse = self.coarse_grain(self.fine)

        # Coarse-scale evolution (sigma_2)
        coarse_next = coarse + dt * self.coarse_diffusivity * self._laplacian_1d(coarse)
        lifted_coarse = self.lift_to_fine(coarse_next)

        # Fine-scale evolution (sigma_1) + inter-scale coupling toward lifted coarse state
        fine_next = (
            self.fine
            + dt * self.fine_diffusivity * self._laplacian_1d(self.fine)
            + dt * self.coupling_strength * (lifted_coarse - self.fine)
        )

        # Boundary operator B_partial at left edge (index 0)
        fine_next[0] += dt * self.coupling_strength * (self.boundary_inflow - fine_next[0])

        diag = self.check_scale_breakdown(fine_next, self.coarse_grain(fine_next))
        self.fine = fine_next
        self.history.append(diag)

        if diag.breakdown_triggered and on_breakdown is not None:
            on_breakdown(diag)

        return diag


def run_demo() -> None:
    rng = np.random.default_rng(42)
    # 32 fine cells -> 8 coarse blocks of size 4, seeded with a sharp step & local noise
    initial_fine = np.concatenate([np.full(12, 0.2), np.full(20, 0.9)])
    initial_fine += rng.normal(0.0, 0.12, size=initial_fine.size)

    engine = MultiScaleCouplingEngine(
        fine_state=initial_fine,
        block_size=4,
        fine_diffusivity=0.10,
        coarse_diffusivity=0.20,
        coupling_strength=0.45,
        boundary_inflow=1.0,
        thresholds=ScaleThresholds(
            max_gradient=0.25,
            max_local_variance=0.015,
            max_boundary_flux=0.40,
        ),
    )

    for _ in range(15):
        diag = engine.step(dt=0.1)
        status = "BREAKDOWN" if diag.breakdown_triggered else "COUPLED"
        print(
            f"t={diag.step:02d} | {status:9s} | "
            f"grad={diag.max_gradient:.3f} | var={diag.max_subgrid_variance:.4f} | "
            f"flux={diag.boundary_flux:.3f}"
            + (f" | {', '.join(diag.reasons)}" if diag.reasons else "")
        )


if __name__ == "__main__":
    run_demo()