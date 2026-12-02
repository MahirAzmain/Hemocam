# AGENTS.md

Repository guidance for AI coding agents working on **Hemocam**, an Android application that estimates hemoglobin non-invasively from skin and fingernail images.

This file describes the intended engineering workflow. Treat the checked-in source code, Gradle configuration, model files, and current documentation as the source of truth whenever they differ from this guide.

## 1. Project context

The project has used the following technologies and components:

- **Android:** Kotlin, Android SDK, and CameraX for image capture.
- **Python integration:** Chaquopy for running Python-based processing from Android.
- **Image processing:** OpenCV and NumPy.
- **Machine learning:** a TensorFlow Lite hand-detection component and a Scikit-learn regression model for hemoglobin estimation.

The current repository may not contain every component listed above, and implementation details may have changed. Inspect the repository before making assumptions about module names, package names, model formats, tensor dimensions, or the execution flow.

## 2. First steps before changing code

1. Read the root `README`, this file, and any instructions in subdirectories.
2. Inspect the project structure, Gradle files, Python requirements, and model-loading code.
3. Trace the relevant flow from camera capture through image preprocessing and model inference to the displayed result.
4. Identify existing tests and build commands from the repository configuration. Do not invent commands or dependencies.
5. Check the working tree before editing. Do not overwrite or discard pre-existing user changes.

If a requirement is unclear or the implementation differs from this guide, prefer the code and current project documentation. Ask a focused question only when a safe implementation cannot be determined from the repository.

## 3. Engineering principles

- Make the smallest change that correctly addresses the requested issue.
- Preserve existing application architecture and naming conventions unless the task specifically calls for a refactor.
- Keep Android UI, camera handling, image processing, and model inference responsibilities separate where the existing design permits.
- Avoid adding libraries when the existing Android, Kotlin, or Python tools can solve the problem.
- Handle camera, file, model-loading, and inference failures explicitly. Show a useful user-facing error rather than silently returning a misleading result.
- Do not hide errors with broad exception handling or fabricated default predictions.
- Keep code readable and maintainable. Add comments for non-obvious image-processing or model-contract decisions, not for self-explanatory statements.
- Do not reformat or rewrite unrelated files as part of a focused change.

## 4. Android and Python integration

- Verify the actual Android-to-Python interface before changing function names, argument types, return values, or data formats.
- Keep Kotlin and Python interfaces consistent. Update both sides together when an interface changes.
- Check image dimensions, color-channel order, data types, normalization, crop coordinates, and array layout at integration boundaries.
- Treat model input and output shapes as strict contracts. Read them from the actual model and preprocessing code; never guess or hard-code a shape based on an old note.
- Confirm that model and Python assets are packaged at the paths expected by the application.
- Check Android permissions and lifecycle behavior when modifying camera capture or file access.
- Avoid blocking the main/UI thread with image processing or inference. Follow the project's existing threading approach.

## 5. Machine-learning and image-processing integrity

- Do not change preprocessing, feature extraction, scaling, model coefficients, or prediction post-processing without explaining why the change is needed.
- Keep training-time and inference-time preprocessing identical. In particular, verify image color order, crop selection, resize behavior, feature order, and scaling.
- Do not retrain a model or replace a model asset unless the task explicitly requests it and the required data and evaluation procedure are available.
- Never fabricate evaluation metrics, validation results, clinical performance, or claims of generalization.
- When reporting a model change, state the dataset split and evaluation method used, and distinguish measured results from expected effects.
- Avoid data leakage. Fit preprocessing and model-selection steps only on the training data, then evaluate on held-out data.
- Do not describe Hemocam as a clinically validated diagnostic system. Present its output as an experimental estimate, not a medical diagnosis or a substitute for laboratory testing.

## 6. Privacy and data protection

- Treat patient images, health measurements, metadata, and identifiers as sensitive data.
- Do not commit datasets, patient photographs, identifiable metadata, credentials, API keys, or private records.
- Do not copy real patient data into tests, logs, screenshots, issue descriptions, or sample files.
- Prefer synthetic or suitably de-identified fixtures for tests and examples.
- Do not add telemetry, cloud uploads, analytics, or external data transfer unless explicitly requested and the privacy implications are documented.
- Keep secrets out of source control and use the repository's established configuration mechanism.

## 7. Testing and verification

For each change, choose checks appropriate to its scope:

- **Kotlin/Android:** run the relevant Gradle build or tests using tasks actually defined by the project.
- **Python:** run available unit tests and perform basic checks for imports, input validation, and expected output types.
- **Image processing:** test with controlled sample images and verify image shape, channel order, crop bounds, and feature dimensions.
- **Model integration:** verify model loading and input/output compatibility using the real checked-in model assets where possible.
- **End-to-end flow:** when practical, verify camera capture, preprocessing, inference, and result display on a supported device or emulator.

If a check cannot be run because hardware, model files, datasets, SDK components, or credentials are unavailable, say so clearly. Do not claim that an unrun test passed.

## 8. Dependencies and build configuration

- Inspect existing version constraints before changing Android Gradle Plugin, Gradle, Kotlin, Android SDK, Chaquopy, Python, or ML library versions.
- Avoid unnecessary dependency upgrades, especially when they may affect native compatibility or model inference.
- Explain new dependencies and why they are needed.
- Do not remove compatibility settings or permissions without checking their effect on supported devices.

## 9. Expected response for each task

When finishing a task, provide:

1. A brief summary of what changed and why.
2. The main files or components affected.
3. Tests or build commands actually run, with their outcomes.
4. Any checks not run and the reason.
5. Relevant risks, assumptions, or follow-up work.

Do not claim that a change was deployed, released, or used by other people unless the repository or user provides evidence of that.

## 10. Definition of done

A change is ready when it addresses the requested behavior, respects the existing model and data contracts, handles relevant errors, avoids exposing sensitive data, and has been checked with the most relevant available tests. Documentation should be updated when behavior, setup, model requirements, or developer workflows change.
