📝 Todo App (Vanilla JavaScript)

A simple and clean Todo App built using HTML, CSS and JavaScript.
It allows users to add todos with due dates, delete them and persist data using browser localStorage, so todos remain even after a page refresh.



🚀 Features

➕ Add a todo with a due date

🗑️ Delete individual todos

💾 Persistent storage using localStorage

🔄 Todos remain after browser refresh

🎨 Simple and responsive UI using CSS Grid



🛠️ Tech Stack

HTML – Structure

CSS – Styling (CSS Grid)

JavaScript – Logic & DOM manipulation

Browser localStorage – Data persistence



📂 Project Structure
todo-app/
│
├── index.html      # Main HTML file
├── todo.css        # Styling
├── todo.js         # JavaScript logic
└── README.md       # Project documentation

📸 Preview

A minimal Todo App with input fields for task name and due date, along with Add and Delete buttons.



⚙️ How to Run the Project Locally

1️⃣ Download or Clone the Repository

git clone https://github.com/Preaah05/simple-Todo-App.git


OR

Click Code

Select Download ZIP

Extract the ZIP file

2️⃣ Open the App

Navigate to the project folder

Open index.html in any modern browser
(Chrome, Edge, Firefox, etc.)

✅ That’s it — no server or installation needed!


🧠 How It Works

Todos are stored as objects:

{ item: "Buy groceries", dueDate: "2025-01-01" }


The list is saved using:

localStorage.setItem('todoList', JSON.stringify(todoList));


On page load, todos are retrieved from localStorage and rendered on screen.



📌 Possible Improvements

✏️ Edit existing todos

☑️ Mark todos as completed

⏰ Highlight overdue tasks

🌙 Dark mode

⚛️ Convert to React



🤝 Contributing

Contributions are welcome!
Feel free to fork this repository and submit a pull request.

🙌 Author

Priya Verma
Built as a practice project to strengthen JavaScript fundamentals.
