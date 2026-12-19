<div align="center">

<img src="../../docs/assets/banners/model_training-tests.svg" alt="Training Tests banner" width="100%">

# 🧪 `Model_Training/tests/`

**Training-side tests**

[↑ Model_Training](../README.md)

</div>

```bash
python -m unittest discover Model_Training/tests
```

| File | Covers |
|---|---|
| [`test_pipeline.py`](test_pipeline.py) | fast checks of the properties that make the benchmark trustworthy (leakage-safe splits, windowing, preprocessing, features, evaluation) |
| [`test_session_emg.py`](test_session_emg.py) | BioWave session-folder loading, the `trial` split, real-time smoothing and the EMG training engine (on synthetic session folders in the real format) |
| [`test_app_engine.py`](test_app_engine.py) | headless tests of the Studio's engine (no Qt needed) |

Application tests are in [`/tests`](../../tests/README.md).

---

<div align="center">

[🏠 MyoReach home](../../README.md) · [📚 Documentation](../../docs/README.md) · [👥 Team](../../README.md#-team)

<sub>🦾 <b>MyoReach</b> · Capstone project, Department of CSE, <a href="https://www.ewubd.edu">East West University</a> · Supervised by Dr. Raihan Ul Islam</sub>

</div>
