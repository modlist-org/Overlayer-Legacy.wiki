# AccuracyStats Tags

> This document lists all tags from the AccuracyStats class.

## Overview

The **AccuracyStats** tags report various types of accuracy values:

| Tag | Description |
|-----|-------------|
| `Accuracy` | Current overall accuracy (%) including a small bonus for perfect hits |
| `XAccuracy` | Weighted accuracy (%) accounting for early/late hits and checkpoints |
| `AbsXAccuracy` | Weighted accuracy (%) ignoring checkpoints |
| `MaxAccuracy` | Maximum achievable overall accuracy (%) up to the current tile |
| `MaxXAccuracy` | Maximum weighted accuracy (%) including checkpoint multiplier |
| `AbsMaxXAccuracy` | Maximum weighted accuracy (%) ignoring checkpoints |

> [!NOTE]
> Accuracy is calculated directly as `double` in Overlayer rather than using the game's `scrController.mistakesManager.percentAcc` or `percentXAcc` floats, so minor differences may occur compared to in-game values.