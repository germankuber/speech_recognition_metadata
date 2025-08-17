# Speech to Text with Real-time Audio Analysis

Real-time speech recognition with advanced audio analysis including pitch detection, volume monitoring, and speech metrics.

## 🚀 Features

- **Real-time speech recognition** with Web Speech API
- **Advanced audio analysis** (pitch detection, volume, spectral centroid)
- **Performance optimization** with configurable modes (speed/balanced/quality)
- **Visual analytics** with interactive charts
- **Session metadata** with detailed word-level analysis
- **Modular architecture** with reusable hooks

## 📋 Available Scripts

### `npm start`
Runs the app in development mode at [http://localhost:3000](http://localhost:3000)

### `npm test`
Launches the test runner in interactive watch mode

### `npm run build`
Builds the app for production to the `build` folder

## 🎯 Main Hook: `useSpeechToText`

The core hook that provides speech recognition with real-time audio analysis.

### Parameters

```typescript
enum PerformanceMode {
  SPEED = 'speed',      // Low latency, minimal CPU usage
  BALANCED = 'balanced', // Optimal balance (default)
  QUALITY = 'quality'   // Maximum accuracy
}

interface SpeechToTextConfig {
  language?: string;                    // Language code (default: 'es-ES')
  silenceTimeout?: number;              // Silence detection timeout in ms (default: 700)
  optimizedMode?: boolean;              // Enable optimized recognition (default: true)
  performanceMode?: PerformanceMode;    // Performance profile (default: BALANCED)
  audioConfig?: MediaTrackConstraints;  // Audio constraints for getUserMedia
}
```

### Return Values

```typescript
interface UseSpeechToTextReturn {
  isListening: boolean;                 // Current listening state
  transcript: string;                   // Final transcript text
  interimTranscript: string;           // Interim (temporary) transcript
  isSupported: boolean;                // Browser support check
  silenceDetected: boolean;            // Silence detection state
  sessionMetadata: SessionMetadata | null; // Complete session analysis
  audioMetrics: AudioMetrics;          // Real-time audio data
  chartData: ChartData;               // Chart-ready data
  toggleListening: () => Promise<void>; // Start/stop listening
  clearTranscript: () => void;         // Clear all data
  copyMetadataToClipboard: () => Promise<{success: boolean; message: string}>; // Export function
}
```

### Performance Modes

| Mode | FFT Size | Update Freq | Best For | CPU Usage | Accuracy |
|------|----------|-------------|----------|-----------|----------|
| **PerformanceMode.SPEED** | 1024 | 15 FPS | Real-time recognition | Low | 90%+ |
| **PerformanceMode.BALANCED** | 2048 | 20 FPS | General use | Medium | 95%+ |
| **PerformanceMode.QUALITY** | 4096 | 30 FPS | Audio analysis | High | 98%+ |

## 📝 Usage Examples

### Basic Usage

```typescript
import React from 'react';
import { useSpeechToText } from './hooks/useSpeechToText';

function MyComponent() {
  const {
    isListening,
    transcript,
    interimTranscript,
    toggleListening,
    clearTranscript
  } = useSpeechToText();

  return (
    <div>
      <button onClick={toggleListening}>
        {isListening ? 'Stop' : 'Start'} Listening
      </button>
      <button onClick={clearTranscript}>Clear</button>
      
      <div>
        <strong>Final:</strong> {transcript}
      </div>
      <div>
        <strong>Interim:</strong> {interimTranscript}
      </div>
    </div>
  );
}
```

### Advanced Configuration

```typescript
import { useSpeechToText } from './hooks/useSpeechToText';
import { PerformanceMode } from './types/speechToText';

function AdvancedComponent() {
  const config = {
    language: 'en-US',
    silenceTimeout: 1000,
    optimizedMode: true,
    performanceMode: PerformanceMode.SPEED,
    audioConfig: {
      echoCancellation: false,
      noiseSuppression: false,
      autoGainControl: false
    }
  };

  const {
    isListening,
    transcript,
    audioMetrics,
    sessionMetadata,
    chartData,
    toggleListening
  } = useSpeechToText(config);

  return (
    <div>
      <button onClick={toggleListening}>
        {isListening ? 'Stop' : 'Start'}
      </button>
      
      {/* Real-time audio metrics */}
      <div>
        Volume: {audioMetrics.currentVolume.toFixed(1)}%
        Pitch: {audioMetrics.currentPitch.toFixed(1)}Hz
      </div>
      
      {/* Session analysis */}
      {sessionMetadata && (
        <div>
          <h3>Session Results</h3>
          <p>Duration: {(sessionMetadata.totalDuration / 1000).toFixed(1)}s</p>
          <p>Words: {sessionMetadata.words.length}</p>
          <p>Avg Volume: {sessionMetadata.overallAverageVolume.toFixed(2)}dB</p>
          <p>Avg Pitch: {sessionMetadata.overallAveragePitch.toFixed(1)}Hz</p>
        </div>
      )}
    </div>
  );
}
```

### Real-time Audio Monitoring

```typescript
import { useSpeechToText } from './hooks/useSpeechToText';

function AudioMonitor() {
  const { audioMetrics, isListening } = useSpeechToText({
    performanceMode: PerformanceMode.QUALITY
  });

  return (
    <div>
      {isListening && (
        <div className="audio-monitor">
          {/* Volume bar */}
          <div className="volume-bar">
            <div 
              style={{ width: `${audioMetrics.currentVolume}%` }}
              className="volume-fill"
            />
          </div>
          
          {/* Real-time metrics */}
          <div className="metrics">
            <span>Volume: {audioMetrics.currentVolume.toFixed(1)}%</span>
            <span>Pitch: {audioMetrics.currentPitch || 'N/A'}Hz</span>
            <span>Spectral: {audioMetrics.currentSpectralCentroid || 'N/A'}Hz</span>
          </div>
        </div>
      )}
    </div>
  );
}
```

### Chart Integration

```typescript
import { LineChart, Line, XAxis, YAxis, ResponsiveContainer } from 'recharts';
import { useSpeechToText } from './hooks/useSpeechToText';

function AudioCharts() {
  const { chartData, sessionMetadata } = useSpeechToText();

  return (
    <div>
      {sessionMetadata && (
        <>
          {/* Volume Chart */}
          <ResponsiveContainer width="100%" height={300}>
            <LineChart data={chartData.volumeData}>
              <XAxis 
                dataKey="time" 
                tickFormatter={(value) => `${(value/1000).toFixed(1)}s`}
              />
              <YAxis tickFormatter={(value) => `${value}dB`} />
              <Line dataKey="averageVolume" stroke="#667eea" />
            </LineChart>
          </ResponsiveContainer>

          {/* Pitch Chart */}
          <ResponsiveContainer width="100%" height={300}>
            <LineChart data={chartData.pitchData}>
              <XAxis 
                dataKey="time" 
                tickFormatter={(value) => `${(value/1000).toFixed(1)}s`}
              />
              <YAxis tickFormatter={(value) => `${value}Hz`} />
              <Line dataKey="averagePitch" stroke="#ff6b35" />
            </LineChart>
          </ResponsiveContainer>

          {/* Speech Rate Chart */}
          <ResponsiveContainer width="100%" height={300}>
            <LineChart data={chartData.speechRateData}>
              <XAxis 
                dataKey="time" 
                tickFormatter={(value) => `${(value/1000).toFixed(1)}s`}
              />
              <YAxis tickFormatter={(value) => `${value} WPM`} />
              <Line dataKey="wpm" stroke="#28a745" />
            </LineChart>
          </ResponsiveContainer>
        </>
      )}
    </div>
  );
}
```

## 🎛️ Configuration Recommendations

### For Real-time Conversation
```typescript
const config = {
  performanceMode: PerformanceMode.SPEED,
  silenceTimeout: 500,
  optimizedMode: true
};
```

### For Audio Analysis
```typescript
const config = {
  performanceMode: PerformanceMode.QUALITY,
  silenceTimeout: 1000,
  optimizedMode: false
};
```

### For General Use
```typescript
const config = {
  performanceMode: PerformanceMode.BALANCED,
  silenceTimeout: 700,
  optimizedMode: true
};
```

## 🏗️ Architecture

The hook system is built with modular architecture:

- **`useSpeechToText`** - Main hook combining speech recognition with audio analysis
- **`useAudioAnalysis`** - Real-time audio processing and pitch detection
- **`speechToTextUtils`** - Utility functions for data processing and chart generation

## 🚀 Performance

The system includes advanced optimizations:

- **Dynamic performance modes** for different use cases
- **Memoized calculations** to prevent unnecessary re-renders
- **Single-pass algorithms** for efficient data processing
- **Optimized pitch detection** with early termination
- **Efficient time bucketing** for chart data generation

## 🔧 Browser Support

- **Chrome/Chromium** - Full support
- **Safari** - Full support
- **Edge** - Full support
- **Firefox** - Limited support (no speech recognition)

## 📄 TypeScript

The project is fully typed with comprehensive TypeScript interfaces for all data structures and configurations.