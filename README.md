# VoiceRoot

**Category:** #personal-expression · Built for the AWS "Amplify Your Ideas" hackathon on AWS Amplify Gen 3.

Dialects die quietly. Grandma's voice shouldn't. VoiceRoot records elders telling stories in their own dialect, keeps the original voice, transcribes it, and weaves it into a family timeline.

## Why
Every two weeks, a language dies. Dialects die faster, uncounted, inside families. When a grandparent passes, the family keeps photos but loses the voice — the accent, the jokes, the exact way she said your name. VoiceRoot is a one-tap recorder built for that moment: no account for the elder, no typing, just talk.

## How it works
1. Tap record, elder speaks in dialect
2. Original audio is preserved; speech-to-text drafts a transcript
3. Family edits the transcript together — the correction itself becomes memory
4. Stories accumulate into a timeline grandchildren can hear, not just read

## Stack
- AWS Amplify Gen 3 hosting + managed Postgres + email sign-in
- Browser MediaRecorder + Web Speech API for capture
- Built with the AWS Agent Toolkit `aws-amplify` skill

## Run cost
Amplify free Basic plan: $0/month at family scale.
