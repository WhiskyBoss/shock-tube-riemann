# 激波管黎曼求解器 Shock Tube Riemann Solver

Exact Riemann solver vs MUSCL finite-volume scheme for the Sod shock tube
(1-D compressible Euler equations), in a single self-contained `index.html`
(zero external dependencies, zh-Hant UI).

## Features
- Exact solver: nonlinear wave-curve equation fL(p)+fR(p)+(uR−uL)=0 solved by
  Newton iteration (shock Rankine–Hugoniot / rarefaction isentropic branches
  auto-selected), star pressure/velocity/densities, wave speeds, full
  similarity sampling incl. vacuum (123 problem) handling.
  Standard Sod gives p* ≈ 0.30313, u* ≈ 0.92745.
- MUSCL scheme: primitive-variable reconstruction with selectable limiter
  (minmod / MC / superbee / none / first-order), HLLC flux, SSP-RK2,
  CFL-controlled timestepping; non-oscillatory capture of rarefaction,
  contact and shock with limiters on.
- Presets (Sod, Lax, 123 vacuum, strong shock) plus custom initial states,
  γ, cell count, CFL, time scrub/play; ρ/u/p/Mach plots with wave markers,
  x–t wave diagram, density L1 error vs exact. `window.__app` exposes the
  solvers for testing.

## Disclaimer
非營利教育用途。教學模型／近似：一維理想氣體 Euler 方程，忽略黏性、熱傳導
與真實氣體效應，不構成工程設計依據。
