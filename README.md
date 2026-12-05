# Power Series Unfolding Simulator

An interactive, single-file web simulator designed to build visual and physical intuition for **power series**, **centers ($c$)**, **layer-by-layer polynomial expansion**, and **convergence boundaries**.

## What It Demonstrates

- **Unfolding Outward from the Center:** Step through degrees $N = 0$ to $N = 12$ (or click **Auto-Unfold**) to watch a flat line ($N=0$) tilt into a ramp ($N=1$), bend into a parabola ($N=2$), and add higher-order "wiggles" to match the target function.
- **Draggable Center Pin ($c$):** Drag the blue pin directly on the graph—or use the slider—to move your home base $c$ and see how the polynomial reshapes itself around the new point of interest.
- **The "Hugging Zone":** Highlights the green region around $c$ where the polynomial $P_N(x)$ stays within $0.08$ of the true function $f(x)$, showing how adding terms pushes your accurate prediction zone outward.
- **Newest Term Isolation:** Toggle **"Show Newest Term Alone"** to plot $a_N(x - c)^N$ in purple and see how higher powers stay quiet near $c$ before waking up further out.
- **Interactive Probe:** Hover (or touch) anywhere on the graph to inspect the exact position $x$, the step distance $(x - c)$, the true value $f(x)$, the polynomial prediction $P_N(x)$, and the absolute error $|f(x) - P_N(x)|$.
- **Convergence Bubble & Wall:** Switch to $f(x) = \frac{1}{1 - x}$ to see the vertical asymptote ("wall") at $x = 1$ and watch how moving $c$ changes the radius of convergence $R = |1 - c|$.

## Included Functions

- $\cos(x)$
- $\sin(x)$
- $e^x$
- $\frac{1}{1 - x}$



### 🚀 [Launch the Live Simulator](https://itsnooans.github.io/Learning_Power_Series//)


## How to Use

### Run Locally
No build tools or dependencies are required. Simply download `index.html` (or `power_series_simulator.html`) and open it directly in any modern web browser.

### Host Live on GitHub Pages
1. Make sure the simulator file is named `index.html` in the root of your repository.
2. Go to your repository **Settings → Pages**.
3. Under **Build and deployment**, set the source to **Deploy from a branch**.
4. Select `main` and `/ (root)`, then click **Save**.
5. Your live simulator link will appear at the top of the Pages settings within a minute or two.

## Built With

- Vanilla JavaScript & HTML5 Canvas API
- [Tailwind CSS](https://tailwindcss.com/) (via CDN)
