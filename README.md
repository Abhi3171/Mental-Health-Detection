# Mental Health Detection Chatbot

## 📋 Project Overview

A responsive mental health tracking chatbot UI built with **Vanilla JavaScript** and **HTML/CSS**. This project detects user emotions and provides supportive responses from a comprehensive JSON database.

### ✨ Key Features

- **Vanilla JavaScript** implementation without frameworks or dependencies
- **Real-time chat interface** with dynamic message display
- **Emotion detection** from user input
- **50+ mental health responses** in JSON format
- **Media support** (images, videos, audio, PDFs)
- **Responsive design** with modern CSS styling
- **Fetch API** for backend communication
- **User-friendly UI** with message bubbles and color differentiation

---

## 🛠️ Technologies Used

| Technology | Purpose |
|-----------|----------|
| **HTML5** | Semantic markup & structure |
| **CSS3** | Styling, flexbox, animations |
| **Vanilla JavaScript** | Frontend logic & interactivity |
| **Fetch API** | Asynchronous HTTP requests |
| **JSON** | Response database |
| **Flask** (Backend) | Server-side processing |

---

## 📁 Project Structure

```
├── index.html          # Main chat interface (HTML + CSS + JavaScript)
├── responses.json      # Mental health Q&A database
└── README.md           # Project documentation
```

---

## 🎯 Vanilla JavaScript Features Implemented

### 1. **Event Handling**
```javascript
document.getElementById('user-input-form').addEventListener('submit', function(event) {
    event.preventDefault();
    sendMessage();
});
```
- Listens for form submission
- Prevents default page reload behavior
- Triggers message sending function

### 2. **Fetch API (AJAX)**
```javascript
fetch('/mybot', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ 'data': userInput })
})
.then(response => response.json())
.then(data => { /* Handle response */ })
.catch(error => console.error('Error:', error));
```
- Sends user input to Flask backend
- Receives chatbot response
- Handles promises and error handling

### 3. **DOM Manipulation**
```javascript
var userInput = document.getElementById('user-input').value;
chatContainer.innerHTML += '<div class="user-message">...</div>';
```
- Dynamically updates chat container
- Creates message elements on-the-fly
- Auto-scrolls to latest message

### 4. **String Processing**
```javascript
function makeLinksClickable(text) {
    var regex = /(https?:\/\/[^\s]+)/g;
    return text.replace(regex, '<a class="link" href="$1">$1</a>');
}
```
- Regular expressions for URL detection
- String replacement for formatting
- Clickable link generation

### 5. **Media Type Detection**
```javascript
function displayImages(text) {
    if (text.includes(".jpg") || text.includes(".png")) {
        return '<img src="' + text + '">';
    } else if (text.includes(".mp4")) {
        return '<video controls><source src="' + text + '"></video>';
    }
}
```
- Detects file types
- Renders appropriate media elements
- Supports images, videos, audio, PDFs

---

## 💬 JSON Response Database

The `responses.json` file contains 50+ emotion-based Q&A pairs:

```json
[
  [
    "I am feeling happy.",
    "Keep doing the activities that bring you joy!"
  ],
  [
    "I am feeling sad.",
    "If you're feeling sad, try taking a walk outside..."
  ]
]
```

**Emotions Covered:**
- Happy, Sad, Stressed, Anxious, Overwhelmed
- Lonely, Unmotivated, Guilty, Frustrated, Grateful
- Angry, Bored, Hopeful, Confused, Insecure
- Excited, Embarrassed, Scared, Jealous, Burnt Out
- Peaceful, Nervous, Hopeless, Betrayed, Trapped
- And more...

---

## 🎨 UI/UX Features

### Responsive Design
- Mobile-first approach
- Adapts to different screen sizes
- Max-width: 600px container

### Message Styling
- **User messages**: Green bubbles (right-aligned)
- **Bot messages**: Blue bubbles (left-aligned)
- Smooth hover transitions
- Auto-scroll to latest message

### Interactive Elements
- Rounded input field with focus effects
- Green send button with hover animation
- Chat container with scrolling
- Visual feedback on all interactions

---

## 🚀 How It Works

```
1. User types message in input field
2. Clicks "Send" button (or presses Enter)
3. Form submission event triggers sendMessage()
4. Message displayed in chat instantly
5. Fetch API sends POST request to backend
6. Backend processes input (emotion detection)
7. Backend returns appropriate response from JSON
8. Response displayed in chat
9. URL/media detected and formatted
10. Input field cleared for next message
```

---

## 📊 Data Structure

### JSON Format (Q&A Pairs)
```json
[
  ["User Input", "Bot Response"],
  ["User Input", "Bot Response"],
  ...
]
```

### Fetch Request Body
```json
{
  "data": "user message here"
}
```

### Expected Response
```
String response from backend
```

---

## 💻 Code Learning Points

### For Resume/Portfolio:
- ✅ Vanilla JavaScript without frameworks
- ✅ Fetch API & asynchronous programming
- ✅ DOM manipulation & event handling
- ✅ CSS3 responsive design
- ✅ JSON data structure management
- ✅ Frontend-backend integration
- ✅ Error handling & promises
- ✅ Regular expressions & string processing

### Skills Demonstrated:
- Frontend Development
- API Integration
- Responsive Web Design
- JavaScript ES6+
- HTML5 & CSS3
- JSON Data Management
- UX/UI Implementation

---

## 🔧 Setup & Installation

### Prerequisites
- Python 3.7+
- Flask (Backend)
- ChatterBot (Optional, for NLP)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Abhi3171/Mental-Health-Detection.git
   cd Mental-Health-Detection
   ```

2. **Open index.html** in a browser
   ```bash
   # On Windows
   start index.html
   
   # On macOS
   open index.html
   
   # On Linux
   xdg-open index.html
   ```

3. **Or use Python's simple HTTP server**
   ```bash
   python -m http.server 8000
   # Visit: http://localhost:8000
   ```

4. **Connect to Flask Backend** (if deployed)
   - Update `fetch('/mybot', ...)` URL in index.html
   - Point to your Flask backend endpoint

---

## 🎓 Educational Value

This project is excellent for learning:

✅ **JavaScript Fundamentals**
- Event listeners & handling
- DOM manipulation
- Function definitions
- Variable declarations

✅ **Asynchronous Programming**
- Fetch API basics
- Promise handling (.then(), .catch())
- JSON parsing

✅ **Web Design**
- CSS Flexbox
- Responsive design
- Animations & transitions
- Color theory & UX

✅ **Frontend Best Practices**
- Clean code structure
- Separation of concerns
- Error handling
- User experience optimization

---

## 🌟 Future Enhancements

- [ ] Add sentiment analysis for better emotion detection
- [ ] Implement conversation history saving
- [ ] Add dark mode toggle
- [ ] Multi-language support
- [ ] Voice input/output using Web Speech API
- [ ] User authentication & data persistence
- [ ] Advanced NLP for response selection
- [ ] Emoji reactions for quick mood selection
- [ ] Integration with ML models
- [ ] Analytics dashboard

---

## 📝 Usage Example

```
User: "I am feeling stressed."
Bot: "Take a break! Step outside for fresh air, stretch, or practice deep breathing. 
      You could also call a close friend or organize your tasks to regain a sense of control."

User: "Thank you for your help."
Bot: "My pleasure! I'm here whenever you need support."
```

---

## 🤝 Contributing

Feel free to fork this repository and submit pull requests with improvements!

### Contribution Areas:
- Add more emotion-based responses
- Improve UI/UX design
- Optimize JavaScript code
- Add accessibility features
- Enhance documentation

---

## 📄 License

This project is open source and available under the MIT License.

---

## 👨‍💻 Author

**Abhishek Mahato**
- GitHub: [@Abhi3171](https://github.com/Abhi3171)
- Repository: [Mental-Health-Detection](https://github.com/Abhi3171/Mental-Health-Detection)

---

## 📞 Support

If you have any questions or suggestions, feel free to:
- Open an issue on GitHub
- Contact via email or social media
- Check the documentation

---

## 🎯 Key Takeaways

**What This Project Demonstrates:**

1. **Frontend Development Skills**
   - Building responsive, interactive UIs
   - Using modern JavaScript (Fetch API, Promises)
   - CSS3 styling with animations

2. **API Integration**
   - Sending/receiving data via HTTP
   - JSON data handling
   - Error handling & edge cases

3. **User Experience**
   - Intuitive UI design
   - Real-time feedback
   - Accessibility considerations

4. **Data Management**
   - JSON structure & formatting
   - Data-driven responses
   - Scalable response database

---

**Happy Coding! 💻✨**