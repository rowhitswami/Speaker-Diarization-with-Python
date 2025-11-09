## Speaker Diarization

Speaker Diarization is the process of partitioning an audio stream into homogeneous segments according to the speaker identity — in simple terms, it answers the question *“Who spoke when?”*.

### Key Steps
1. **Voice Activity Detection (VAD)** — detects when someone is speaking vs silence.
2. **Feature Extraction** — converts audio into numerical representations (like MFCCs).
3. **Speaker Embedding** — uses models (e.g., x-vectors) to represent each speaker’s voice.
4. **Clustering** — groups similar voice segments to assign them to the same speaker.

###Techniques
- **Traditional**: GMM + BIC, HMM-based clustering
- **Modern (Deep Learning)**: x-vectors, d-vectors, spectral clustering

### Applications
- Meeting transcription
- Call center analytics
- Podcast and video indexing
- Forensic and surveillance audio

---

### References
- [Speaker Diarization Overview - PyTorch Blog](https://pytorch.org/blog/tag/speaker-diarization/)
- [Kaldi Speaker Diarization Tutorial](https://kaldi-asr.org/doc/diarization.html)
- [Wikipedia - Speaker Diarization](https://en.wikipedia.org/wiki/Speaker_diarization)
