# Accuracy Stats Tags

> This document lists all tags from the AccuracyStats class.

## Overview

The **Accuracy Stats** tags report various types of accuracy values:

| Tag | Description |
|-----|-------------|
| `Accuracy` | Current overall accuracy (%) including a small bonus for perfect hits |
| `XAccuracy` | Weighted accuracy (%) accounting for early/late hits and checkpoints |
| `AbsXAccuracy` | Weighted accuracy (%) ignoring checkpoints |
| `MaxAccuracy` | Maximum achievable overall accuracy (%) up to the current tile |
| `MaxXAccuracy` | Maximum weighted accuracy (%) including checkpoint multiplier |
| `AbsMaxXAccuracy` | Maximum weighted accuracy (%) ignoring checkpoints |

> [!NOTE]
> Overlayer calculates accuracy values directly as `double` because the game's `scrController.mistakesManager` variables `percentAcc` and `percentXAcc` are `float`. This may cause minor differences compared to in-game values, but the calculation remains precise.