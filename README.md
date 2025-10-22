# ClipFlow AI - Interactive Video Processing System

A comprehensive AI-powered platform for analyzing videos and generating interactive elements, specifically optimized for automotive industry content. The system uses multiple AI models to extract frames, analyze content, generate storyboards, and create production-ready interactive video configurations.

## 🚀 Features

### Core Capabilities
- **Frame-by-Frame Analysis**: Extracts frames from videos and analyzes them using Phi-4 Vision AI
- **Brand Color Detection**: Automatically detects and analyzes brand colors for consistent theming
- **Position Detection**: Uses OCR and computer vision to identify safe zones for interactive elements
- **Interactive Storyboard Generation**: Creates detailed storyboards using DeepSeek AI
- **Technical Config Generation**: Produces production-ready JavaScript configurations using fine-tuned GPT-4.1 Mini

### Automotive Industry Focus
- **Vehicle Analysis**: Specialized in analyzing cars, trucks, SUVs, and commercial vehicles
- **Manufacturing Context**: Identifies production facilities, assembly lines, and manufacturing processes
- **Brand Integration**: Detects automotive logos, colors, and branding elements
- **Product Showcase Optimization**: Optimized layouts for single product focus (vehicles, engines, wheels, etc.)

## 🛠️ Technology Stack

### AI Models
- **Phi-4 Vision**: Frame analysis and content understanding
- **DeepSeek**: Interactive storyboard generation
- **GPT-4.1 Mini (Fine-tuned)**: Technical configuration generation
- **Whisper**: Audio transcription (local processing)

### Libraries
- **OpenCV**: Video processing and frame extraction
- **MoviePy**: Video manipulation and audio processing
- **EasyOCR**: Text detection and positioning
- **Scikit-learn**: Brand color clustering and analysis
- **Azure AI Inference**: API integration for AI models

## 📁 Project Structure

```
clipflowai/
├── clipai_v1.ipynb          # Main processing notebook
├── trial1.ipynb             # Testing notebook
├── video_processing_output/ # Generated outputs
│   ├── frames/              # Extracted video frames
│   ├── audio/               # Audio chunks
│   ├── frame_analysis_*.json # Frame analysis results
│   ├── frame_analysis_*.txt # Human-readable analysis
│   ├── interactive_storyboard_*.md # Generated storyboards
│   └── interactive_config_*.js # Production configurations
└── README.md                # This file
```

## 🚀 Quick Start

### Prerequisites
1. **Python Environment**: Anaconda or Python 3.8+
2. **API Keys**: 
   - Azure Phi-4 API key
   - DeepSeek API key
   - Azure GPT-4.1 Mini API key (fine-tuned model)

### Installation
1. Clone the repository
2. Install required packages:
```bash
pip install opencv-python moviepy pydub openai azure-ai-inference requests numpy pandas matplotlib openai-whisper ffmpeg-python easyocr scikit-learn
```

### Configuration
1. Create a `.env` file with your API keys:
```env
PHI_ENDPOINT=your_azure_phi4_endpoint
PHI_API_KEY=your_phi4_api_key
DEEPSEEK_API_KEY=your_deepseek_api_key
GPT4_MINI_ENDPOINT=your_azure_gpt4_endpoint
GPT4_MINI_API_KEY=your_gpt4_api_key
GPT4_MINI_MODEL_NAME=your_fine_tuned_model_name
```

2. Update the configuration in the notebook:
```python
CONFIG = {
    'PHI_ENDPOINT': os.getenv('PHI_ENDPOINT'),
    'PHI_API_KEY': os.getenv('PHI_API_KEY'),
    'DEEPSEEK_API_KEY': os.getenv('DEEPSEEK_API_KEY'),
    'GPT4_MINI_ENDPOINT': os.getenv('GPT4_MINI_ENDPOINT'),
    'GPT4_MINI_API_KEY': os.getenv('GPT4_MINI_API_KEY'),
    'GPT4_MINI_MODEL_NAME': os.getenv('GPT4_MINI_MODEL_NAME'),
    'FRAME_INTERVAL': 1,  # Extract 1 frame per second
    'AUDIO_CHUNK_DURATION': 30,  # 30-second audio chunks
    'OUTPUT_DIR': 'video_processing_output'
}
```

## 📋 Usage Workflow

### Step 1: Load Video
```python
VIDEO_PATH = "path/to/your/video.mp4"
video_clip = VideoFileClip(VIDEO_PATH)
```

### Step 2: Extract Frames
```python
frame_data = extract_frames_per_second(VIDEO_PATH, CONFIG['OUTPUT_DIR'], CONFIG['FRAME_INTERVAL'])
```

### Step 3: Analyze Frames
```python
results, json_file, txt_file, brand_analysis = analyze_frames_with_brand_colors(
    frame_data, phi_client, CONFIG['OUTPUT_DIR']
)
```

### Step 4: Generate Storyboard
```python
storyboard, storyboard_file = create_interactive_storyboard_from_txt(txt_file, CONFIG['DEEPSEEK_API_KEY'])
```

### Step 5: Generate Technical Config
```python
config_code, config_file = generate_configs_from_storyboard(
    storyboard_file, gpt4_mini_client, CONFIG['GPT4_MINI_MODEL_NAME']
)
```

## 🎯 Interactive Elements

### Supported Element Types
- **BUTTON**: Interactive buttons with custom actions
- **HOTSPOT**: Clickable areas on video content
- **TEXT**: Overlay text elements
- **CAROUSEL**: Image carousels for product showcases
- **INFO**: Information panels
- **FORM**: Contact and inquiry forms
- **SPECS_PANEL**: Product specification displays
- **SHARE_BUTTON**: Video sharing functionality

### Automotive-Specific Elements
- **Product Feature Buttons**: Exterior, Interior, Performance, Specifications
- **Vehicle Comparison Tools**: Side-by-side vehicle comparisons
- **Test Drive Scheduling**: Direct integration with dealership systems
- **Financing Calculators**: Payment and financing tools
- **360° View Triggers**: Interactive vehicle exploration

## 🎨 Brand Integration

### Color Detection
- Automatically detects primary, secondary, and accent colors from video frames
- Generates consistent color palettes across the video
- Provides UI color recommendations for interactive elements

### Position Safety
- Uses OCR to detect text regions and avoid overlays
- Identifies important objects and calculates safe zones
- Provides 9 standard positioning options (corners, center, edges)

## 📊 Output Files

### Analysis Files
- `frame_analysis_*.json`: Complete frame analysis data
- `frame_analysis_*.txt`: Human-readable analysis report
- `interactive_storyboard_*.md`: Detailed storyboard with element specifications
- `interactive_config_*.js`: Production-ready JavaScript configuration

### Configuration Format
```javascript
const videoConfig = {
  videoURL: 'YOUR_VIDEO_URL_HERE',
  video_config: {
    interactions: {
      'button-exterior': {
        id: 'button-exterior',
        name: 'Exterior Features',
        type: 'BUTTON',
        startTime: 5,
        endTime: 30,
        position: { top: 85, left: 20, width: 60, height: 10 },
        style: {
          backgroundColor: '#eeedeb',
          color: '#333333',
          opacity: 0.75
        },
        action: {
          type: 'Redirect',
          url: '/exterior-gallery'
        }
      }
    }
  }
};
```

## 🔧 Customization

### Frame Analysis
- Adjust `FRAME_INTERVAL` for different frame extraction rates
- Modify analysis prompts for different industries
- Customize brand color detection parameters

### Storyboard Generation
- Update prompts for different content types
- Modify interactive element suggestions
- Adjust positioning strategies

### Technical Configuration
- Fine-tune the GPT-4.1 Mini model for specific config formats
- Customize element styling and positioning
- Add new element types and actions

## 🚨 Troubleshooting

### Common Issues
1. **API Rate Limits**: Increase delays between API calls
2. **Memory Issues**: Reduce frame resolution or processing batch size
3. **Position Overlaps**: Review generated configs and adjust positioning
4. **Model Errors**: Check API keys and model deployment status

### Performance Optimization
- Use lower frame intervals for faster processing
- Process videos in segments for large files
- Cache analysis results to avoid reprocessing

## 📈 Future Enhancements

- **Real-time Processing**: Live video analysis capabilities
- **Multi-language Support**: International content processing
- **Advanced Analytics**: User interaction tracking and optimization
- **Template System**: Pre-built templates for common use cases
- **API Integration**: REST API for external system integration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the troubleshooting section
- Review the example configurations

---

**ClipFlow AI** - Transforming videos into interactive experiences with AI-powered analysis and generation.
