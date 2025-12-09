# 👁️ Smart Eye - AI-Powered Safety Detection System

An advanced computer vision system for real-time hazard and PPE (Personal Protective Equipment) detection in industrial environments.

## 🚀 Features

- **Real-time Hazard Detection**: Fire, heavy vehicles, forklifts, ladders, and personnel
- **PPE Compliance Monitoring**: Helmets, safety vests, boots, and gloves detection
- **Interactive Web Interface**: Built with Streamlit for easy video upload and analysis
- **Comprehensive Reports**: AI-generated PDF reports with incident analysis
- **Video Processing**: Annotated output videos with detected hazards highlighted

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Smart-Eye
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download AI Models**
   - Place `combine-row-17.pt` in `models/` directory (Hazard detection)
   - Place `ppe-v3-manual-aug-200.pt` in `models/` directory (PPE detection)

## 🎯 Usage

1. **Start the application**
   ```bash
   streamlit run main.py
   ```

2. **Access the web interface**
   - Open your browser and go to `http://localhost:8501`
   - Upload a video or use the default sample
   - Click "Start Safety Analysis" to begin processing

3. **Download Results**
   - Processed video with hazard annotations
   - Detailed PDF safety report

## 📁 Project Structure

```
Smart-Eye/
├── main.py              # Streamlit web application
├── video_processor.py   # Core video processing logic
├── report_generator.py  # PDF report generation
├── utils.py            # Utility functions
├── models/             # AI model files
├── videos/             # Sample videos
└── requirements.txt    # Python dependencies
```

## 🔍 Detection Capabilities

### Hazard Detection
- Heavy vehicles
- Fire incidents
- Forklift operations
- Ladder usage
- Personnel tracking

### PPE Compliance
- Safety helmets
- High-visibility vests
- Safety boots
- Protective gloves

## 📊 Output

- **Annotated Video**: Visual detection results with bounding boxes
- **PDF Report**: Executive summary, incident breakdown, and recommendations
- **Real-time Analysis**: Progress tracking during video processing

## ⚡ Requirements

- Python 3.8+
- OpenCV
- Ultralytics YOLO
- Streamlit
- Matplotlib

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.

---

**Developed by Bacancy | Smart Eye Division**
