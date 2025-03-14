Welcome to the JDXI-Editor wiki!

# JD-Xi Editor Wiki

Welcome to the **JD-Xi Editor Wiki**, your guide to using and contributing to the JD-Xi Editor project!

## About the JD-Xi Editor
The JD-Xi Editor is an open-source application written in Python using the Qt framework and RtMidi. It provides a user-friendly interface for controlling and managing the Roland JD-Xi synthesizer, minimizing menu diving and enhancing workflow.

### Features
- **Keyboard Interface** with MIDI integration
- **Preset Selection** with search functionality
- **Octave Key Control**
- **Digital Synths 1 & 2**, including three partials per synth
- **Analog Synth**
- **Effects:** Reverb, Delay, Vocoder
- **Arpeggiator**
- **MIDI Configuration Tools**
- **Log Viewer and MIDI Debugger**

### Planned Features
- **Drum Editor**
- **Pattern Sequencer** (if feasible)

## Getting Started
Since there are no pre-built binaries yet, you'll need to run the editor from the source code.

### Installation Steps
1. Clone the repository:
   ```sh
   git clone https://github.com/markxbrooks/JDXI-Editor.git
   ```
2. Navigate into the project folder:
   ```sh
   cd JDXI-Editor
   ```
3. Create a virtual environment:
   ```sh
   python -m venv venv
   ```
4. Activate the virtual environment:
   - On macOS/Linux:
     ```sh
     source venv/bin/activate
     ```
   - On Windows:
     ```sh
     venv\Scripts\activate
     ```
5. Install dependencies:
   ```sh
   python -m pip install -r requirements.txt
   ```
6. Run the JD-Xi Editor:
   ```sh
   python -m jdxi_editor.main
   ```

## Screenshots
### Main Interface
*Control the JD-Xi's parameters in real-time.*

### Digital & Analog Synth Editors
*Modify and fine-tune synth parameters.*

### Effects & Arpeggiator
*Manage reverb, delay, and vocoder effects.*

### MIDI Debugger
*Monitor and troubleshoot MIDI messages.*

## Contributing
We welcome contributions! If you’d like to help improve the editor, please check out the [[Contribution Guide](https://chatgpt.com/c/67d46dac-1fb8-8012-8af1-4a2cd8173bfa#)](#).

## Credits
- **Qt Framework** for UI development
- **RtMidi** for MIDI handling
- **Cursor.ai & qtawesome** for UI elements
- **Roland** for an amazing synthesizer

## License
The JD-Xi Editor is licensed under the MIT License. See [[LICENSE](https://chatgpt.com/LICENSE)](../LICENSE) for details.

---
[[Back to Repository](https://github.com/markxbrooks/JDXI-Editor)](https://github.com/markxbrooks/JDXI-Editor)