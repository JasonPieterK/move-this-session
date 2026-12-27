# Handoff: trillo

> Illustration only. Every detail here is made up.

Date: 2026-01-15 · From: Claude Duet · To: local agent · Why: model training needs the local machine

## Goal on the other side
A trained model file that the app loads, with its test score written in the README.

## The app
trillo. (Example) A mobile app that sorts photos into albums. Expo, TypeScript.

## Where it lives
- Repo: https://github.com/example/trillo (private)
- Branch and commit: handoff/2026-01-15-train-model @ 0000000
- Other places: none

## Rules
- Small commits. Ask before any deploy.

## Done
- Album screen (checked)
- Upload flow (unchecked)

## Not done
- Model training: no GPU here
- Loading the model in the app

## Stopped in the middle
`app/sort.tsx`: the results list renders, tapping an item does nothing.

## Queued
1. Settings screen

## Next steps
1. Put the training images in `data/` and confirm the count with the user.
2. Write `train/train.py` and run one epoch as a smoke test.

## How to run and test
```bash
npm install
npx expo start
npm test
```

## Only on the new device
Train the sorting model. Input: `data/`. Done: `assets/model.tflite` exists and its test score is recorded.

## Did not travel
- `.env` (`EXPO_PUBLIC_API_URL`): copy from your password manager
- Training images: on your own drive

## Open questions
- What score is good enough? `REPLACE_ME_TARGET_ACCURACY`

## Proposals (not agreed)
- Keep 20% of the images only for testing.
