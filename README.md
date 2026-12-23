# Study notebooks

Jupyter notebooks I write to study a subject by programming it. Each one
starts from almost nothing and builds the idea step by step, in plain
Python, with figures along the way. They are written to be read, and also
to be run and changed.

Why notebooks: I think programming is still one of the best ways to really
understand how something works, and a notebook is an ideal place to do it.
I wrote about this idea in
[Learning to program is less useful to build things, but it's still a very powerful way to understand how they work](https://cjauvin.github.io/posts/learning-to-program/).

## The notebooks

| Notebook | What it covers |
|---|---|
| [Integrated Information Theory, from scratch](integrated-information/iit_basics.ipynb) | Tononi's theory of consciousness, and its number φ, computed from nothing on tiny networks of on/off units. |
| [Visualizing the Riemann zeta function](riemann-zeta/zeta.ipynb) | The zeta function seen from several angles: domain colouring, a 3D landscape, the critical line and its zeros, and the explicit formula that goes from zeros to primes. |
| [Inside the zeta function: the walk behind each value](riemann-zeta/zeta_walk.ipynb) | A single value of zeta, seen as a walk of shrinking steps, and why that walk is so wild. |
| [What is a digital sample?](digital-sampling/sampling.ipynb) | Digital sound as a list of numbers: sample rate, aliasing, bit depth, WAV files, and a small sampler, all with plain Python lists. |
| [Galois and the symmetry of equations](galois/galois.ipynb) | Why there is a formula for equations of degree 2, 3 and 4 but not 5, through the symmetries of their solutions. |

GitHub shows the notebooks with their saved results. The interactive
widgets and the audio players only work when you run them yourself.

## Running them

With [uv](https://docs.astral.sh/uv/):

```bash
uv run jupyter lab
```
