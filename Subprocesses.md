# Capture

## Command Line Arguments

```
MyCRT Capture Process

  Runs a capture on a target database

Usage

  mycrt-capture --id number [Options...]

Options

  --id number                    The id of this capture, used to communicate with the MyCRT DB and S3 REQUIRED
  -m, --mock                     Whether or not the capture should be performed as a mock
  -i, --interval number          Frequency of the processing interval in ms.
  -o, --intervalOverlap number   The amount of overlap time between metric retrievals.
  -s, --supervised               Whether or not this capture is supervised by the MyCRT service

```

# Replay

## Command Line Arguments

```
MyCRT Replay Process

  Runs a replay on a target database

Usage

  mycrt-replay --id number --captureId number [Options...]

Options

  --id number                    The id of this replay, used to communicate with the
                                 MyCRT DB and S3 REQUIRED
  --captureId number             The id of the associated capture that is being replayed
                                 REQUIRED
  -m, --mock                     Whether or not the replay should be performed as a mock
  -i, --interval number          Frequency of the processing interval in ms.
  -o, --intervalOverlap number   The amount of overlap time between metric retrievals.
  -s, --supervised               Whether or not this replay is supervised by the MyCRT
                                 service
```
