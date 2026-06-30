# CyrillicFlow

A Progressive Web App (PWA) for learning Cyrillic script and vocabulary across multiple languages.

## Supported Languages

- Russian
- Ukrainian
- Belarusian
- Mongolian
- Macedonian
- Serbian
- Kazakh
- Kyrgyz
- Tajik

## Features

- **Character Learning**: Interactive character viewer with pronunciation and writing practice
- **Vocabulary Mastery**: Track your vocabulary progress with spaced repetition
- **Spaced Repetition Flashcards**: SM-2 algorithm for efficient learning
- **Quiz Mode**: Test your knowledge with multiple quiz types
- **Story Reading**: Interactive stories with word-by-word translation
- **Sentence Builder**: Practice constructing sentences
- **Language Comparison**: Compare greetings, phrases, and vowels across languages
- **Progress Tracking**: Streak system, achievements, and statistics
- **Offline Support**: PWA with service worker for offline access

## Getting Started

1. Open `index.html` in a modern web browser
2. Select your preferred language
3. Start learning characters and vocabulary

## File Structure

```
CyrillicFlow/
├── data/                    # Language data JSON files
│   ├── russian.json
│   ├── ukrainian.json
│   ├── belarusian.json
│   ├── mongolian.json
│   ├── macedonian.json
│   ├── serbian.json
│   ├── kazakh.json
│   ├── kyrgyz.json
│   └── tajik.json
├── images/                  # PWA icons and images
├── audio/                   # Audio files (optional)
├── index.html              # Main entry point
├── config.js               # Configuration and language loading
├── manifest.json           # PWA manifest
├── sw.js                   # Service worker
├── style.css               # Styles
├── progress.js             # Progress tracking and SRS
├── language.html/js        # Language selection
├── characters.html/js      # Character listing
├── viewer.html/script.js   # Character viewer
├── flashcards.html/js      # Spaced repetition flashcards
├── quiz.html/js            # Quiz mode
├── stories.html/js         # Story listing
├── storyViewer.html/js     # Story viewer
├── sentence.html/js        # Sentence builder
├── vocabulary.html         # Vocabulary mastery
├── achievements.html       # Achievements and badges
├── compare.html            # Language comparison
├── search.html/js          # Word search
└── contact.html            # Contact form
```

## Data Structure

Each language JSON file contains:
- `language`: Language name
- `consonants`: Array of consonant characters with sounds and examples
- `vowelSigns`: Vowel signs and their sounds
- `vocabulary`: Array of vocabulary words with meanings
- `sentences`: Array of example sentences
- `stories`: Object with story content

## PWA Installation

CyrillicFlow is a Progressive Web App. On supported browsers:
1. Open the app in your browser
2. Look for the "Install" or "Add to Home Screen" option
3. Follow the prompts to install

## Offline Support

The service worker caches all necessary files for offline access. Once loaded, the app works without an internet connection.

## Browser Compatibility

- Chrome/Edge (recommended)
- Firefox
- Safari (with some limitations)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Speech Synthesis

The app uses the Web Speech API for pronunciation. Voice availability depends on your browser and operating system.

## License

This project is part of the IndieFlow language learning suite.

## Contributing

To add a new language:
1. Create a JSON file in the `data/` folder following the existing structure
2. Add the language to the language selection in `language.html`
3. Update the service worker cache list in `sw.js`
4. Add language-specific voice codes in relevant JavaScript files
