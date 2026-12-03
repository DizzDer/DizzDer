<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/night-coding.gif">
  <img src="assets/night-coding.jpg" width="1080" alt="A programmer at a window above the city. Cherry petals drift past as two lines of C++ parse and schedule a build.">
</picture>

# Hey, I'm Kuat

I started coding with Python about four years ago. These days I write C++ tools and web apps. I'm also into anime.

### Why is the linker waiting?

[dag-planner](https://github.com/DizzDer/dag-planner) takes a list of tasks and works out which ones can run together. In the example below, both compile jobs start at 2. The UI finishes at 5, but the linker waits until 7 for the core. Speeding up the UI would save zero time on this build.

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/pipeline.gif">
  <img src="assets/pipeline.png" alt="Six tasks take 13 time units. Fetch runs from 0 to 2, compile_core from 2 to 7, compile_ui from 2 to 5, link from 7 to 8, test from 8 to 12, and package from 12 to 13.">
</picture>

[Example input](https://github.com/DizzDer/dag-planner/blob/main/examples/pipeline.txt) · [Planner code](https://github.com/DizzDer/dag-planner/blob/main/include/dag_planner.hpp)

### A few other things I've built

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/project-terminal.gif">
  <img src="assets/project-terminal.png" alt="The terminal lists bounded-executor, durable-journal, dag-planner and Async-price-tracker-.">
</picture>

- [durable-journal](https://github.com/DizzDer/durable-journal) — a log that can recover if the last write stops halfway through a record.
- [bounded-executor](https://github.com/DizzDer/bounded-executor) — a C++ thread pool with a hard limit on how much work can queue up.
- [Async Price Tracker](https://github.com/DizzDer/Async-price-tracker-) — a Python service that keeps a price history and sends an alert when a price drops below your target.

<details>
<summary>Tools I use</summary>

- **Languages** · Python, C++, C#, JavaScript, SQL
- **Web** · HTML, CSS, React, Node.js, Express, FastAPI, Django
- **Data & tooling** · PostgreSQL, MySQL, Redis, Git, GitHub, Linux, Docker

</details>

### Find me

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/night-train.gif">
  <img src="assets/night-train.png" width="960" alt="A pixel-art train crosses a viaduct above the city at night.">
</picture>

[Email](mailto:kuatkanatuly2007@gmail.com) · [Telegram](https://t.me/dizzder) · [My Telegram channel](https://t.me/DizzDerX) · [X](https://x.com/DizzDerX)
