# task-pulse
Just for practice
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TaskPulse — Simple Project Tracker</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <main class="container">
    <header>
      <h1>TaskPulse</h1>
      <p>Lightweight daily task tracker built to master Git & GitHub.</p>
    </header>

    <form id="task-form">
      <input type="text" id="task-input" placeholder="Add a new deliverable..." required />
      <button type="submit">Add</button>
    </form>

    <ul id="task-list"></ul>
  </main>
  <script src="app.js"></script>
</body>
</html>
:root {
  --bg: #0f1117;
  --card: #1a1d27;
  --accent: #a855f7;
  --text: #f3f4f6;
  --muted: #9ca3af;
}

* { box-sizing: border-box; font-family: system-ui, sans-serif; }
body { background: var(--bg); color: var(--text); display: flex; justify-content: center; padding: 3rem 1rem; margin: 0; }
.container { width: 100%; max-width: 480px; background: var(--card); padding: 2rem; border-radius: 12px; border: 1px solid #2d3142; }
h1 { margin: 0 0 0.25rem; font-size: 1.5rem; }
p { margin: 0 0 1.5rem; color: var(--muted); font-size: 0.9rem; }
form { display: flex; gap: 0.5rem; margin-bottom: 1.5rem; }
input { flex: 1; padding: 0.65rem 0.9rem; border-radius: 8px; border: 1px solid #374151; background: #11131a; color: var(--text); }
button { background: var(--accent); color: #fff; border: none; padding: 0.65rem 1.1rem; border-radius: 8px; font-weight: 600; cursor: pointer; }
ul { list-style: none; padding: 0; margin: 0; display: grid; gap: 0.5rem; }
li { display: flex; justify-content: space-between; align-items: center; background: #11131a; padding: 0.75rem 1rem; border-radius: 8px; }
li.done span { text-decoration: line-through; color: var(--muted); }
.delete-btn { background: transparent; color: #ef4444; padding: 0.2rem 0.5rem; font-size: 0.85rem; }
const form = document.getElementById("task-form");
const input = document.getElementById("task-input");
const list = document.getElementById("task-list");

let tasks = JSON.parse(localStorage.getItem("taskpulse_items")) || [];

function saveAndRender() {
  localStorage.setItem("taskpulse_items", JSON.stringify(tasks));
  list.innerHTML = "";

  tasks.forEach((task, index) => {
    const li = document.createElement("li");
    if (task.done) li.classList.add("done");

    const span = document.createElement("span");
    span.textContent = task.text;
    span.style.cursor = "pointer";
    span.onclick = () => {
      tasks[index].done = !tasks[index].done;
      saveAndRender();
    };

    const del = document.createElement("button");
    del.textContent = "Remove";
    del.className = "delete-btn";
    del.onclick = () => {
      tasks.splice(index, 1);
      saveAndRender();
    };

    li.append(span, del);
    list.appendChild(li);
  });
}

form.addEventListener("submit", (e) => {
  e.preventDefault();
  tasks.push({ text: input.value.trim(), done: false });
  input.value = "";
  saveAndRender();
});

saveAndRender();
