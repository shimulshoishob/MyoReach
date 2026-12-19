<div align="center">

<img src="docs/assets/banners/contributing.svg" alt="Contributing banner" width="100%">

</div>

# 🤝 Contributing

Thank you for helping to improve MyoReach.

## 🚀 Set up

```bash
git clone https://github.com/shimulshoishob/MyoReach.git
cd MyoReach
python3 run.py
```

Python 3.11 or later is needed. No armband or arm is required: tick **Simulate the arm**.

## 🔁 Workflow

1. Open an issue that describes the bug or idea.
2. Create a branch, for example `fix/link-timeout` or `feature/new-gesture`.
3. Keep each pull request to one topic and explain what you changed and how you checked it.

## 🧪 Before you open a pull request

```bash
python -m unittest discover tests
```

For changes under `Model_Training/`, also run its [tests](Model_Training/tests/README.md).

## 📏 Rules

- Never weaken a safety layer without discussing it first. Changes to `arm/`, `control/` or `config/arm_config.json` need a test.
- Say in the pull request whether you tried it on the **real arm** or only in simulation.
- Do not commit `secrets.h`, virtual environments, logs or personal recordings.
- Update the folder README when behaviour changes.

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md). Contributions are released under the [MIT License](LICENSE).

---

<div align="center">

[🏠 MyoReach home](README.md) · [📚 Documentation](docs/README.md) · [👥 Team](README.md#-team)

<sub>🦾 <b>MyoReach</b> · Capstone project, Department of CSE, <a href="https://www.ewubd.edu">East West University</a> · Supervised by Dr. Raihan Ul Islam</sub>

</div>
