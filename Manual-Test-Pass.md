# Overview
This is the manual test pass that all Voice Assistant devices pass in order to ensure proper functionally with voice input and output. It validates:
* Barge-in (TTS playback stops when user speaks)
* Device handles [Input hint](https://github.com/Microsoft/botframework-sdk/blob/master/specs/botframework-activity/botframework-activity.md#input-hint) appropriately
* Greeting

## Test setup
* Device should be connected to the Custom Commands Hospitality Demo
* Device should support keyword activation. In this document we will assume "Hey Computer", but it can be anything. 

## Tests cases
  