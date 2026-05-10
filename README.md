# -CT-MRI-Medical-Image-Fusion-dl-project-
Cascaded Deep Learning Pipeline: Designed a 3-stage cascaded multimodal deep learning system for bearing
fault classification, integrating raw vibration signals, statistical features (RMS, kurtosis, crest factor), and envelope
spectra via Hilbert Transform; employed LOCO (Leave-One-Case-Out) cross-validation with stratified 15% splits to
ensure zero data leakage and true generalization across 11 unseen operating conditions.
◦ Physics-Informed ML Pipeline with Interactive Deployment: Implemented a leakage-free 3-stage ML
pipeline combining Isolation Forest for anomaly detection, Logistic Regression for fault-vs-disturbance classification,
and a physics-based rule engine leveraging BPFI, BPFO, and BSF fault frequencies for fault-type diagnosis;
conducted ablation studies, OOD analysis, and ROC/PR curve evaluation, and deployed an interactive diagnostic
interface via Streamlit
