# Robotics DMX

Dependency-free DMX scene registry baseline for robotics, lighting, and motion-control experiments.

```bash
npm test
npm start
```

Endpoints: `GET /health`, `GET /api/scenes`, and `PUT /api/scenes` with an `id` and channel objects containing `address` 1-512 and `value` 0-255.

The scene model is transport-agnostic. Add a serial DMX, Art-Net, sACN, or robot-controller adapter behind the scene contract before connecting physical hardware. Validate outputs in a simulator first.
