# `best.onnx` — Local Image Captcha Inference Contract

## 1. Role in Security Pipeline
Serves as **Tier 1 (Local Zero-Cost)** inside [`modules/captcha_solver`](../modules/captcha_solver.md) for OwO letterword image captchas before escalating to external web providers or manual operator input.

## 2. Runtime & Resource Discipline
- **Shared Single CPU Session**: One inference session is loaded process-wide and reused across all 2–100 managed accounts to keep memory overhead bounded.
- **Image Preprocessing**: In-memory contrast normalization, grayscale/threshold preparation, non-maximum suppression (NMS), and left-to-right character decoding (`3–8` character target window).
- **Graceful Degradation**: On ARM64/Termux nodes lacking prebuilt ONNX runtime packages, the system skips local inference cleanly and delegates to configured external solvers (`config/captcha.toml`) or the manual web control-plane modal.
- **Strict Isolation**: Used strictly for bot-suspicion image captchas — never conflated with HuntBot `BEEP BOOP` password prompts.
