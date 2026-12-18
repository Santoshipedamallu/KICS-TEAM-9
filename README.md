# Katha AI – Tulu & Awadhi Story Generator

An AI-powered full-stack web application that generates creative stories in **English, Tulu, and Awadhi** using Google's Gemini API. It provides multiple genres, customizable story lengths, child-safe generation, text-to-speech, voice input, translation, and PDF downloads.

## 🌟 Features

### 1. User Authentication
- User signup, login, and logout.
- Secure password hashing.
- Session-based authentication.
- Optional Firebase authentication synchronization using REST API.

### 2. AI Story Generation
- Generate stories using the Gemini API.
- Supports three languages:
  - English
  - Tulu
  - Awadhi
- Multiple story genres:
  - Folk
  - Kids
  - Moral
  - Horror
  - Devotional
  - Comedy
  - Fantasy
  - Adventure
  - Nature
  - Wisdom
  - Culture

### 3. Customizable Story Length
Users can select their preferred story length:
- Short – 300 words
- Medium – 600 words
- Long – 1000 words

### 4. Child-Safe Mode
- Provides a child-safe story generation option.
- Helps generate age-appropriate stories.

### 5. Story Management
- Save generated stories to individual user accounts.
- View previously generated stories.
- Open complete story details.
- Delete story history.

### 6. Text-to-Speech (TTS)
- Listen to generated stories using browser speech synthesis.
- Play, pause, and stop controls.
- Language voice mapping:
  - Tulu – kn-IN
  - Awadhi – hi-IN
  - English – en-IN

### 7. Voice Input
- Speech-to-text support for entering story prompts.
- Allows users to provide prompts using their voice.

### 8. PDF Download
- Download generated stories in PDF format.

### 9. Admin Dashboard
- View total registered users.
- View total generated stories.
- Display recent stories.
- Delete stories when required.
- Manage application content.

### 10. User Profile
- Select or upload profile avatars.
- Update username and password.
- Delete story history.
- Delete user account.

### 11. Multilingual Website
- Switch the website interface between English, Tulu, and Awadhi.
- Language selection through the website language switcher.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| AI Integration | Google Gemini API |
| Database | SQLite |
| Authentication | Flask Sessions, Password Hashing |
| Optional Authentication Sync | Firebase REST API |
| Text-to-Speech | Browser Speech Synthesis API |
| Voice Input | Browser Speech Recognition API |
| PDF Generation | Python PDF generation library |

## 📂 Project Structure

```text
katha-full-stack/
│
├── app/
│   ├── __init__.py
│   ├── decorators.py
│   ├── extensions.py
│   ├── firebase_service.py
│   ├── i18n.py
│   ├── models.py
│   ├── utils.py
│   │
│   ├── auth/
│   ├── story/
│   ├── admin/
│   │
│   ├── templates/
│   └── static/
│
├── config.py
├── run.py
├── requirements.txt
├── schema.sql
├── .env.example
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd katha-full-stack
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create your `.env` file using the example:

```bash
copy .env.example .env
```

Add the required configuration:

```env
SECRET_KEY=your_secret_key
GEMINI_API_KEY=your_gemini_api_key
FIREBASE_WEB_API_KEY=your_firebase_api_key
```

Firebase configuration is optional.

**Important:** Never upload your actual `.env` file or API keys to GitHub.

### Step 5: Run the Application

```bash
python run.py
```

### Step 6: Open in Browser

Visit:

```text
http://127.0.0.1:5000
```

## 🔐 Admin Access

By default, newly registered users have the normal user role.

To promote a user to admin, execute the following SQL query in the SQLite database:

```sql
UPDATE users
SET role = 'admin'
WHERE email = 'your-email@example.com';
```

## 🤖 Story Generation Function

The story generation functionality is implemented in:

```text
app/story/services.py
```

Main function:

```python
generate_story(
    prompt,
    language,
    genre,
    length,
    child_safe=False,
    api_key=''
)
```

The function:
- Generates stories based on user prompts.
- Applies language-specific and genre-specific styles.
- Adjusts the output according to the selected story length.
- Adds appropriate story titles.
- Includes a Moral section for the Moral genre.
- Provides a fallback when the AI API is unavailable.

## 🎯 Project Objectives

- Promote regional languages such as Tulu and Awadhi through AI technology.
- Encourage creativity through AI-based storytelling.
- Provide multilingual story generation.
- Make storytelling accessible through voice and text.
- Preserve and promote regional language culture.

## 🚀 Future Enhancements

- Improve regional language generation accuracy.
- Add more Indian regional languages.
- Improve natural-sounding Tulu and Awadhi voice support.
- Add more storytelling styles and customization options.
- Enhance mobile responsiveness and user experience.

## 📌 Conclusion

Katha AI is a multilingual AI storytelling platform designed to make creative storytelling accessible in English, Tulu, and Awadhi. By combining Generative AI with voice interaction, user authentication, story management, and PDF downloads, the application provides an interactive storytelling experience while promoting regional languages and cultural creativity.

---

**Project Name:** Katha AI – Tulu & Awadhi Story Generator

**Project Type:** Full-Stack Web Application

**Domain:** Artificial Intelligence | Generative AI | Web Development
