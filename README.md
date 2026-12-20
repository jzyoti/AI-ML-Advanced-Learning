
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AL Lessons | Learn & Grow</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f4f6fb;
    color: #20243a;
    transition: 0.3s;
}

header {
    background: linear-gradient(135deg, #172554, #4338ca);
    color: white;
    padding: 35px 20px;
    text-align: center;
}

header h1 {
    font-size: 36px;
    margin-bottom: 10px;
}

nav {
    background: #111827;
    padding: 15px;
    text-align: center;
    position: sticky;
    top: 0;
    z-index: 10;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 12px;
    font-weight: bold;
}

nav a:hover {
    color: #a5b4fc;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 30px 20px;
}

.section-title {
    margin: 25px 0 15px;
    color: #3730a3;
}

.search-box {
    display: flex;
    gap: 10px;
    margin: 20px 0;
}

input {
    flex: 1;
    padding: 13px;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    font-size: 16px;
}

button {
    background: #4f46e5;
    color: white;
    border: none;
    padding: 12px 18px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 14px;
}

button:hover {
    background: #3730a3;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 22px;
    border-radius: 12px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.07);
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
}

.card h3 {
    color: #4338ca;
    margin-bottom: 12px;
}

.card p {
    line-height: 1.6;
    margin-bottom: 15px;
}

.progress-area {
    background: white;
    padding: 22px;
    border-radius: 12px;
    margin-top: 25px;
}

.progress-bar {
    height: 13px;
    background: #e5e7eb;
    border-radius: 20px;
    margin-top: 12px;
    overflow: hidden;
}

.progress-fill {
    height: 100%;
    width: 0%;
    background: #22c55e;
    transition: 0.3s;
}

.lesson-detail {
    display: none;
    background: white;
    padding: 25px;
    border-radius: 12px;
    margin-top: 25px;
    line-height: 1.8;
}

.lesson-detail h2 {
    color: #4338ca;
    margin-bottom: 12px;
}

.lesson-detail pre {
    background: #111827;
    color: #a7f3d0;
    padding: 15px;
    border-radius: 8px;
    overflow-x: auto;
    margin: 12px 0;
}

footer {
    background: #111827;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 40px;
}

.dark {
    background: #0f172a;
    color: #f8fafc;
}

.dark .card,
.dark .progress-area,
.dark .lesson-detail {
    background: #1e293b;
    color: white;
}

.dark .section-title,
.dark .card h3,
.dark .lesson-detail h2 {
    color: #a5b4fc;
}

.dark input {
    background: #1e293b;
    color: white;
    border-color: #475569;
}

@media(max-width:600px) {
    header h1 {
        font-size: 27px;
    }

    nav a {
        display: inline-block;
        margin: 6px;
    }

    .search-box {
        flex-direction: column;
    }
}
</style>
</head>

<body>

<header>
    <h1>🚀 AL Lessons</h1>
    <p>Your Learning Journey Starts Here</p>
    <p>Learn Artificial Intelligence, Machine Learning & Web Development</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#lessons">Lessons</a>
    <a href="#progress">Progress</a>
    <button onclick="toggleTheme()">🌙 Theme</button>
</nav>

<main class="container" id="home">

    <h2 class="section-title">Welcome to AL Lessons!</h2>
    <p>
        Improve your skills with simple lessons, examples and practical
        exercises. Learn at your own speed.
    </p>

    <div class="search-box">
        <input
            type="text"
            id="searchInput"
            placeholder="Search lessons..."
            oninput="searchLessons()"
        >
        <button onclick="searchLessons()">Search</button>
    </div>

    <h2 class="section-title" id="lessons">📚 Our Lessons</h2>

    <div class="grid" id="lessonGrid">

        <div class="card" data-search="artificial intelligence ai">
            <h3>🤖 Artificial Intelligence</h3>
            <p>Understand AI, its applications and how intelligent systems work.</p>
            <button onclick="openLesson('ai')">Start Learning</button>
        </div>

        <div class="card" data-search="machine learning ml">
            <h3>🧠 Machine Learning</h3>
            <p>Learn how computers learn from data and make predictions.</p>
            <button onclick="openLesson('ml')">Start Learning</button>
        </div>

        <div class="card" data-search="html web development">
            <h3>🌐 HTML Basics</h3>
            <p>Learn to create web pages using HTML elements and tags.</p>
            <button onclick="openLesson('html')">Start Learning</button>
        </div>

        <div class="card" data-search="css styling web design">
            <h3>🎨 CSS Styling</h3>
            <p>Make beautiful websites using colors, layouts and animations.</p>
            <button onclick="openLesson('css')">Start Learning</button>
        </div>

        <div class="card" data-search="javascript js programming">
            <h3>⚡ JavaScript</h3>
            <p>Add interaction and functionality to your websites.</p>
            <button onclick="openLesson('js')">Start Learning</button>
        </div>

        <div class="card" data-search="python programming">
            <h3>🐍 Python Programming</h3>
            <p>Explore Python basics, variables, loops and functions.</p>
            <button onclick="openLesson('python')">Start Learning</button>
        </div>

    </div>

    <div class="lesson-detail" id="lessonDetail"></div>

    <div class="progress-area" id="progress">
        <h2>📈 Your Learning Progress</h2>
        <p id="progressText">0 of 6 lessons completed</p>
        <div class="progress-bar">
            <div class="progress-fill" id="progressFill"></div>
        </div>
    </div>

</main>

<footer>
    <h3>AL Lessons</h3>
    <p>Keep Learning. Keep Growing. Keep Building.</p>
    <p>© 2026 AL Lessons | All Rights Reserved</p>
</footer>

<script>
const lessons = {
    ai: {
        title: "Artificial Intelligence",
        content: `
            <h3>What is Artificial Intelligence?</h3>
            <p>Artificial Intelligence (AI) is a technology that enables
            computers to perform tasks that normally require human
            intelligence.</p>
            <h3>Examples of AI</h3>
            <ul>
                <li>Voice assistants</li>
                <li>Chatbots</li>
                <li>Image recognition</li>
                <li>Recommendation systems</li>
            </ul>
            <h3>Quick Exercise</h3>
            <p>Find three AI applications that you use in daily life.</p>`
    },

    ml: {
        title: "Machine Learning",
        content: `
            <h3>What is Machine Learning?</h3>
            <p>Machine Learning is a branch of AI where computers
            learn patterns from data and use them to make predictions.</p>
            <h3>Main Types</h3>
            <ul>
                <li>Supervised Learning</li>
                <li>Unsupervised Learning</li>
                <li>Reinforcement Learning</li>
            </ul>
            <h3>Quick Exercise</h3>
            <p>Think about how an email application identifies spam.</p>`
    },

    html: {
        title: "HTML Basics",
        content: `
            <h3>What is HTML?</h3>
            <p>HTML stands for HyperText Markup Language. It creates
            the structure of a web page.</p>
            <h3>Example</h3>
            <pre>&lt;h1&gt;Hello World&lt;/h1&gt;
&lt;p&gt;My first website&lt;/p&gt;
&lt;button&gt;Click Me&lt;/button&gt;</pre>
            <p>Exercise: Create a heading and paragraph in HTML.</p>`
    },

    css: {
        title: "CSS Styling",
        content: `
            <h3>What is CSS?</h3>
            <p>CSS stands for Cascading Style Sheets. It controls
            the appearance of web pages.</p>
            <h3>Example</h3>
            <pre>h1 {
    color: blue;
    text-align: center;
}

p {
    font-size: 18px;
}</pre>
            <p>Exercise: Change the background color of a web page.</p>`
    },

    js: {
        title: "JavaScript",
        content: `
            <h3>What is JavaScript?</h3>
            <p>JavaScript is a programming language that makes
            websites interactive.</p>
            <h3>Example</h3>
            <pre>function sayHello() {
    alert("Hello World!");
}</pre>
            <p>Exercise: Create a button that displays a welcome message.</p>`
    },

    python: {
        title: "Python Programming",
        content: `
            <h3>What is Python?</h3>
            <p>Python is a popular, beginner-friendly programming language.</p>
            <h3>Example</h3>
            <pre>name = "Student"
print("Hello", name)</pre>
            <p>Exercise: Create two variables and print their values.</p>`
    }
};

let completed = JSON.parse(
    localStorage.getItem("alCompleted") || "[]"
);

function openLesson(id) {
    const lesson = lessons[id];
    const detail = document.getElementById("lessonDetail");

    detail.innerHTML = `
        <h2>${lesson.title}</h2>
        ${lesson.content}
        <button onclick="completeLesson('${id}')">
            ✓ Mark as Completed
        </button>
        <button onclick="closeLesson()">Close</button>
    `;

    detail.style.display = "block";
    detail.scrollIntoView({behavior: "smooth"});
}

function closeLesson() {
    document.getElementById("lessonDetail").style.display = "none";
}

function completeLesson(id) {
    if (!completed.includes(id)) {
        completed.push(id);
        localStorage.setItem(
            "alCompleted",
            JSON.stringify(completed)
        );
    }

    updateProgress();
    closeLesson();
    alert("Great job! Lesson completed 🎉");
}

function updateProgress() {
    const total = Object.keys(lessons).length;
    const count = completed.length;
    const percentage = (count / total) * 100;

    document.getElementById("progressText").textContent =
        `${count} of ${total} lessons completed`;

    document.getElementById("progressFill").style.width =
        percentage + "%";
}

function searchLessons() {
    const query = document
        .getElementById("searchInput")
        .value.toLowerCase();

    document.querySelectorAll(".card").forEach(card => {
        const text = (
            card.innerText + " " +
            card.dataset.search
        ).toLowerCase();

        card.style.display =
            text.includes(query) ? "block" : "none";
    });
}

function toggleTheme() {
    document.body.classList.toggle("dark");
}

updateProgress();
</script>

</body>
</html>
