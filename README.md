cat > README.md <<'EOF'
# Bitkey Fraud Detector

**AI‑powered anomaly detection** for Bitkey self‑custody wallets.

- **Unsupervised autoencoder** → 95 % anomaly detection on synthetic data  
- **Real‑time Flask API** + **React dashboard**  
- Built for **Block Builder Fellowship – Jan 2026**

## Quick Start
```bash
conda activate bitkey-fraud
python src/generate_data.py      # synthetic transactions
python src/train_anomaly_detector.py
python backend/app.py           # API on http://127.0.0.1:5000
cd frontend && npm start        # UI on http://localhost:3000
