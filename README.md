# SpeakX - Speaking Practice Evaluator

An AI-powered speaking practice evaluator that assesses communication skills in real-time based on clarity, confidence, and delivery mode.

## Features

### 🎯 Core Functionality
- **Real-time Face Detection**: Uses face-api.js to detect human faces with landmark tracking
- **Voice Analysis**: Audio visualization and voice detection using Web Audio API
- **Smart Evaluation**: Scores based on the evaluation rules:
  - Face + Voice = Full scoring
  - Voice only = 50% confidence deduction
  - No voice/face = 0 scores

### 📊 Evaluation Metrics
- **Clarity Score (0-10)**: Measures speech articulation and structure
- **Confidence Score (0-10)**: Assesses delivery confidence and presence
- **Current Mode Detection**: 
  - Human Face + Voice
  - Only Voice
  - No Voice

### 💡 Intelligent Feedback
- Personalized suggestions to improve clarity
- Actionable tips to boost confidence
- Mode-specific recommendations

### 📈 Session Statistics
- Session duration tracking
- Total evaluations count
- Average clarity and confidence scores

## Technology Stack

### Frontend
- **HTML5**: Semantic structure with SEO optimization
- **CSS3**: Modern design with glassmorphism, gradients, and animations
- **Vanilla JavaScript**: No framework dependencies
- **face-api.js**: Face detection and landmark recognition
- **Web Audio API**: Real-time audio analysis and visualization
- **MediaDevices API**: Camera and microphone access

### Backend (Optional - Enables AI Features)
- **Node.js + Express**: RESTful API server
- **Gemini AI**: Google's generative AI for intelligent evaluation
- **dotenv**: Environment variable management
- **CORS**: Cross-origin resource sharing
- **Multer**: Audio file handling

## 🤖 AI-Powered Features

When you set up the backend with Gemini API:
- **Intelligent Speech Analysis**: AI evaluates your speaking patterns
- **Personalized Feedback**: Context-aware suggestions based on your performance
- **Advanced Scoring**: More accurate clarity and confidence metrics
- **Natural Language Processing**: Better understanding of speech content

**Without backend:** The app works perfectly with local evaluation algorithms!

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Edge, Safari)
- Webcam and microphone
- Local web server (for camera permissions)

### Installation

#### Option 1: Frontend Only (Local Evaluation)

1. **Clone or download** the project files to your computer

2. **Start a local server**:

   Using Python:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   ```

   Using Node.js:
   ```bash
   npx serve
   ```

   Using VS Code:
   - Install "Live Server" extension
   - Right-click on `index.html` → "Open with Live Server"

3. **Open in browser**:
   ```
   http://localhost:8000
   ```

#### Option 2: With AI Backend (Recommended)

1. **Install Node.js dependencies**:
   ```bash
   npm install
   ```

2. **Get your Gemini API key**:
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create an API key
   - Copy the key

3. **Configure environment**:
   - Open the `.env` file
   - Add your API key:
     ```
     GEMINI_API_KEY=your_api_key_here
     ```

4. **Start the backend**:
   ```bash
   npm start
   ```

5. **Start the frontend** (in a separate terminal):
   ```bash
   python -m http.server 8000
   ```

6. **Open in browser**:
   ```
   http://localhost:8000
   ```

📖 **For detailed backend setup instructions, see [BACKEND_SETUP.md](BACKEND_SETUP.md)**

### Usage

1. **Start Practice**
   - Click the "Start Practice" button
   - Allow camera and microphone permissions
   - Your video feed will appear with face detection overlay

2. **Practice Speaking**
   - Speak naturally into your microphone
   - Watch the audio visualizer respond to your voice
   - Observe face detection landmarks in real-time

3. **Get Evaluated**
   - Click "Evaluate Now" to receive your scores
   - Review your Clarity and Confidence scores
   - Read personalized feedback suggestions

4. **Stop Practice**
   - Click "Stop Practice" when finished
   - Review session statistics

## Evaluation Rules

The evaluator follows these strict rules:

| Condition | Clarity | Confidence | Mode |
|-----------|---------|------------|------|
| Face ✅ + Voice ✅ | Normal scoring | Normal scoring | Human Face + Voice |
| Face ❌ + Voice ✅ | Normal scoring | **-50% penalty** | Only Voice |
| Face ❌ + Voice ❌ | **0** | **0** | No Voice |

## Features Breakdown

### Real-time Detection
- **Face Detection**: Continuous monitoring with visual feedback
- **Voice Detection**: Audio level analysis with dB display
- **Status Indicators**: Live updates on detection status

### Visual Design
- **Dark Theme**: Easy on the eyes for extended practice
- **Glassmorphism**: Modern frosted glass effects
- **Gradient Accents**: Vibrant purple and cyan color scheme
- **Smooth Animations**: Polished micro-interactions
- **Responsive Layout**: Works on desktop and tablet devices

### Audio Visualization
- Real-time waveform display
- Volume level monitoring
- Visual feedback when speaking

### Face Tracking
- Bounding box around detected face
- 68 facial landmark points
- Confidence-based rendering

## Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome | ✅ Full |
| Firefox | ✅ Full |
| Edge | ✅ Full |
| Safari | ✅ Full |
| Opera | ✅ Full |

## Privacy & Security

- **No data collection**: All processing happens locally in your browser
- **No server uploads**: Video and audio never leave your device
- **Secure access**: Requires HTTPS or localhost for camera/mic access

## Customization

### Modify Evaluation Logic
Edit `app.js` → `calculateClarity()` and `calculateConfidence()` methods

### Change Color Scheme
Edit `style.css` → `:root` variables

### Adjust Detection Sensitivity
Edit `app.js` → Face detection options and audio threshold values

## Troubleshooting

### Camera/Microphone Not Working
- Ensure you've granted permissions
- Check if another app is using the devices
- Try using HTTPS or localhost
- Restart your browser

### Face Detection Not Loading
- Check internet connection (models load from CDN)
- Wait a few seconds for models to download
- Check browser console for errors

### No Audio Visualization
- Ensure microphone is not muted
- Check system audio settings
- Try speaking louder

## Future Enhancements

- [ ] Integration with Gemini API for AI-powered analysis
- [ ] Speech-to-text transcription
- [ ] Emotion detection from facial expressions
- [ ] Voice tone analysis
- [ ] Session history and progress tracking
- [ ] Export evaluation reports
- [ ] Multi-language support
- [ ] Practice prompts and scenarios

## Credits

- **Face Detection**: [face-api.js](https://github.com/vladmandic/face-api) by Vladimir Mandic
- **Fonts**: [Google Fonts](https://fonts.google.com/) - Inter & JetBrains Mono
- **Icons**: Custom SVG icons

## License

This project is open source and available for educational and personal use.

---

**Built with ❤️ for better communication skills**
