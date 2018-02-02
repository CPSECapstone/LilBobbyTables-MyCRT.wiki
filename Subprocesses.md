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

TODO