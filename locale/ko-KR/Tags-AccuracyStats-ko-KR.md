# 정확도 상태 Tags

> 이 문서는 AccuracyStats 클래스에서 제공하는 모든 태그를 설명합니다.

## 개요

**정확도 상태** 태그는 다양한 유형의 정확도 값을 표시합니다.

| 태그 | 설명 |
|-----|-------------|
| `Accuracy` | 정확 판정에 대한 소량의 보너스를 포함한 현재 전체 정확도 (%) |
| `XAccuracy` | 빠름/느림 판정과 체크포인트를 고려한 가중 정확도 (%) |
| `AbsXAccuracy` | 체크포인트를 제외하고 계산한 가중 정확도 (%) |
| `MaxAccuracy` | 현재 타일까지 달성 가능한 최대 전체 정확도 (%) |
| `MaxXAccuracy` | 체크포인트 배수를 포함한 최대 가중 정확도 (%) |
| `AbsMaxXAccuracy` | 체크포인트를 제외하고 계산한 최대 가중 정확도 (%) |

> [!NOTE]
> Overlayer는 정확도 값을 직접 `double`로 계산합니다. 이는 게임의 `scrController.mistakesManager` 변수인 `percentAcc`와 `percentXAcc`가 `float` 타입이기 때문입니다. 이로 인해 게임 내 값과 약간의 차이가 발생할 수 있지만, 계산 자체는 정확합니다.