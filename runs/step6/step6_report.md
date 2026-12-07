# Step 6 - streaming evaluation (V2 SkelFormer vs V1 FuseMamba-Pose)

V2 decides every 0.5 s from a 2.1 s window; an alarm needs the probability above the threshold, the pose check, and `confirm` decisions in a row (cooldown 10 s). Delay = alarm time - labelled event start. False alarms are counted in normal footage only.

V2 calibrated on val of le2i, caucafall, gmdcsa24, urfall, rlvs (zero false alarms, best recall): violence threshold 0.75 x 1 in a row, gate none, fall threshold 0.5 x 1 in a row, gate drop

## VIOLENCE

### V2, all test datasets

| dataset | events | detected | recall | delay_median_s | false_alarms | normal_hours | fa_per_hour |
|---|---|---|---|---|---|---|---|
| caucafall | 0 | 0 |  |  | 0 | 0.041 | 0.000 |
| gmdcsa24 | 0 | 0 |  |  | 0 | 0.057 | 0.000 |
| hmdb51 | 20 | 0 | 0.000 |  | 10 | 0.507 | 19.7 |
| le2i | 0 | 0 |  |  | 0 | 0.152 | 0.000 |
| rlvs | 200 | 137 | 0.685 | 2.133 | 5 | 0.272 | 18.4 |
| surv | 10 | 4 | 0.400 | 2.133 | 0 | 0.003 | 0.000 |
| ubifights | 146 | 32 | 0.219 | 3.667 | 36 | 1.718 | 20.9 |
| urfall | 0 | 0 |  |  | 0 | 0.019 | 0.000 |
| vioperu | 28 | 5 | 0.179 | 3.133 | 0 | 0.039 | 0.000 |
| ALL | 404 | 178 | 0.441 | 2.133 | 51 | 2.808 | 18.2 |

### V1 vs V2 on the same test videos

| dataset | model | events | detected | recall | delay_median_s | false_alarms | normal_hours | fa_per_hour |
|---|---|---|---|---|---|---|---|---|
| ALL | V1 | 243 | 166 | 0.683 | 2.667 | 4 | 0.585 | 6.843 |
| ALL | V2 | 238 | 146 | 0.613 | 2.133 | 5 | 0.583 | 8.579 |
| caucafall | V1 | 0 | 0 |  |  | 0 | 0.041 | 0.000 |
| caucafall | V2 | 0 | 0 |  |  | 0 | 0.041 | 0.000 |
| gmdcsa24 | V1 | 0 | 0 |  |  | 0 | 0.057 | 0.000 |
| gmdcsa24 | V2 | 0 | 0 |  |  | 0 | 0.057 | 0.000 |
| le2i | V1 | 0 | 0 |  |  | 0 | 0.152 | 0.000 |
| le2i | V2 | 0 | 0 |  |  | 0 | 0.152 | 0.000 |
| rlvs | V1 | 200 | 152 | 0.760 | 2.667 | 3 | 0.272 | 11.0 |
| rlvs | V2 | 200 | 137 | 0.685 | 2.133 | 5 | 0.272 | 18.4 |
| surv | V1 | 15 | 4 | 0.267 | 2.667 | 0 | 0.005 | 0.000 |
| surv | V2 | 10 | 4 | 0.400 | 2.133 | 0 | 0.003 | 0.000 |
| urfall | V1 | 0 | 0 |  |  | 0 | 0.019 | 0.000 |
| urfall | V2 | 0 | 0 |  |  | 0 | 0.019 | 0.000 |
| vioperu | V1 | 28 | 10 | 0.357 | 2.667 | 1 | 0.039 | 25.7 |
| vioperu | V2 | 28 | 5 | 0.179 | 3.133 | 0 | 0.039 | 0.000 |

## FALL

### V2, all test datasets

| dataset | events | detected | recall | delay_median_s | false_alarms | normal_hours | fa_per_hour |
|---|---|---|---|---|---|---|---|
| caucafall | 10 | 9 | 0.900 | 0.933 | 0 | 0.041 | 0.000 |
| gmdcsa24 | 15 | 10 | 0.667 | 1.533 | 2 | 0.057 | 35.3 |
| hmdb51 | 0 | 0 |  |  | 0 | 0.507 | 0.000 |
| le2i | 19 | 10 | 0.526 | 1.463 | 0 | 0.152 | 0.000 |
| rlvs | 0 | 0 |  |  | 0 | 0.272 | 0.000 |
| surv | 0 | 0 |  |  | 0 | 0.003 | 0.000 |
| ubifights | 0 | 0 |  |  | 0 | 1.718 | 0.000 |
| urfall | 5 | 4 | 0.800 | 1.717 | 0 | 0.019 | 0.000 |
| vioperu | 0 | 0 |  |  | 0 | 0.039 | 0.000 |
| ALL | 49 | 33 | 0.673 | 1.433 | 2 | 2.808 | 0.712 |

### V1 vs V2 on the same test videos

| dataset | model | events | detected | recall | delay_median_s | false_alarms | normal_hours | fa_per_hour |
|---|---|---|---|---|---|---|---|---|
| ALL | V1 | 50 | 23 | 0.460 | 1.633 | 6 | 0.585 | 10.3 |
| ALL | V2 | 49 | 33 | 0.673 | 1.433 | 2 | 0.583 | 3.432 |
| caucafall | V1 | 10 | 2 | 0.200 | 1.058 | 0 | 0.041 | 0.000 |
| caucafall | V2 | 10 | 9 | 0.900 | 0.933 | 0 | 0.041 | 0.000 |
| gmdcsa24 | V1 | 15 | 11 | 0.733 | 1.867 | 5 | 0.057 | 88.2 |
| gmdcsa24 | V2 | 15 | 10 | 0.667 | 1.533 | 2 | 0.057 | 35.3 |
| le2i | V1 | 19 | 9 | 0.474 | 1.460 | 0 | 0.152 | 0.000 |
| le2i | V2 | 19 | 10 | 0.526 | 1.463 | 0 | 0.152 | 0.000 |
| rlvs | V1 | 0 | 0 |  |  | 0 | 0.272 | 0.000 |
| rlvs | V2 | 0 | 0 |  |  | 0 | 0.272 | 0.000 |
| surv | V1 | 0 | 0 |  |  | 0 | 0.005 | 0.000 |
| surv | V2 | 0 | 0 |  |  | 0 | 0.003 | 0.000 |
| urfall | V1 | 6 | 1 | 0.167 | 2.200 | 1 | 0.019 | 51.5 |
| urfall | V2 | 5 | 4 | 0.800 | 1.717 | 0 | 0.019 | 0.000 |
| vioperu | V1 | 0 | 0 |  |  | 0 | 0.039 | 0.000 |
| vioperu | V2 | 0 | 0 |  |  | 0 | 0.039 | 0.000 |

## VioPeru look-alikes (fp_eval, 87 videos): V2 violence alarms 0

V1 violence alarms on the same videos: 7
