# Pricing

Features and unit prices vary with model services. This topic introduces the billing formulas and unit prices for each model to help you check and compare model prices.

> **Tip**

> To learn about the billing method and detailed billing rules, see [Model service billing](model-service-pricing.md).

> **tip**

> Pricing notes：\* Unless otherwise specified, prices use the following units:

> \* Token prices are **USD per million tokens**. Cache\-storage prices are **USD per million tokens per hour**.

> \* Image generation prices are **per image**.

> \* 3D generation prices are **per call**.

* > The peak and off\-peak hours for DeepSeek\-V4.1\-Flash series models are as follows:

   * > **Peak hours**: (UTC+8) Monday to Friday, 09:00\-12:00 and 14:00\-18:00.

   * > **Off\-peak hours**: All times other than the peak hours listed above are off\-peak hours.

## Large language models

### Pricing

#### Non\-audio input

**Standard**

|Provider |Model ID |Prompt length (K tokens) |<br>Input<br> |<br>Cached input<br> |<br>Cache storage<br> |<br>Output<br> |
|---|---|---|---|---|---|---|
|ByteDance |`dola-seed-2-1-turbo-260628` |[0, 256] |<br>$0.50<br> |<br>$0.10<br> |<br>$0.0083<br> |<br>$2.50<br> |
||`seed-2-0-lite-260428` |[0, 128] |<br>$0.25<br> |<br>$0.05<br> |<br>$0.0083<br> |<br>$2.00<br> |
|||(128, 256] |<br>$0.50<br> |<br>$0.10<br> |<br>$0.0083<br> |<br>$4.00<br> |
||`seed-2-0-mini-260428` |[0, 128] |<br>$0.10<br> |<br>$0.02<br> |<br>$0.0083<br> |<br>$0.40<br> |
|||(128, 256] |<br>$0.20<br> |<br>$0.04<br> |<br>$0.0083<br> |<br>$0.80<br> |
||`seed-2-0-pro-260328` |[0, 128] |<br>$0.50<br> |<br>$0.10<br> |<br>$0.0083<br> |<br>$3.00<br> |
|||(128, 256] |<br>$1.00<br> |<br>$0.20<br> |<br>$0.0083<br> |<br>$6.00<br> |
||`seed-2-0-code-preview-260328` |[0, 128] |<br>$0.50<br> |<br>$0.10<br> |<br>$0.0083<br> |<br>$3.00<br> |
|||(128, 256] |<br>$1.00<br> |<br>$0.20<br> |<br>$0.0083<br> |<br>$6.00<br> |
|DeepSeek |`deepseek-v4-1-flash-economy-261214` |Off\-peak hours |<br>$0.12<br> |<br>$0.002<br> |<br>$0.0083<br> |<br>$0.48<br> |
|||Peak hours |<br>$0.24<br> |<br>$0.005<br> |<br>$0.0083<br> |<br>$0.96<br> |
||`deepseek-v4-1-flash-261214` |Off\-peak hours |<br>$0.15<br> |<br>$0.003<br> |<br>$0.0083<br> |<br>$0.60<br> |
|||Peak hours |<br>$0.30<br> |<br>$0.006<br> |<br>$0.0083<br> |<br>$1.20<br> |
||`deepseek-v4-1-flash-economy-261017` |Off\-peak hours |<br>$0.12<br> |<br>$0.002<br> |<br>$0.0083<br> |<br>$0.48<br> |
|||Peak hours |<br>$0.24<br> |<br>$0.005<br> |<br>$0.0083<br> |<br>$0.96<br> |
||`deepseek-v4-1-flash-261017` |Off\-peak hours |<br>$0.15<br> |<br>$0.003<br> |<br>$0.0083<br> |<br>$0.60<br> |
|||Peak hours |<br>$0.30<br> |<br>$0.006<br> |<br>$0.0083<br> |<br>$1.20<br> |
||`deepseek-v4-1-flash-260910` |Off\-peak hours |<br>$0.15<br> |<br>$0.003<br> |<br>$0.0083<br> |<br>$0.60<br> |
|||Peak hours |<br>$0.30<br> |<br>$0.006<br> |<br>$0.0083<br> |<br>$1.20<br> |
||`deepseek-v4-pro-ga-260813` |Not applicable |<br>$1.32<br> |<br>$0.044<br> |<br>$0.0083<br> |<br>$3.96<br> |
||`deepseek-v4-flash-ga-260731` |Not applicable |<br>$0.44<br> |<br>$0.014<br> |<br>$0.0083<br> |<br>$1.32<br> |
||`deepseek-v4-pro-260425` |Not applicable |<br>$1.32<br> |<br>$0.044<br> |<br>$0.0083<br> |<br>$3.96<br> |
||`deepseek-v4-flash-260425` |Not applicable |<br>$0.44<br> |<br>$0.014<br> |<br>$0.0083<br> |<br>$1.32<br> |
|Z.ai |`glm-5-4-261123` |Not applicable |<br>$1.40<br> |<br>$0.26<br> |<br>Not supported<br> |<br>$4.40<br> |
||`glm-5-3-flash-260828` |Not applicable |<br>$0.15<br> |<br>$0.03<br> |<br>$0.0083<br> |<br>$0.50<br> |
||`glm-5-2-260617` |Not applicable |<br>$1.40<br> |<br>$0.26<br> |<br>$0.0083<br> |<br>$4.40<br> |

**Fast**

|Model ID |<br>Prompt length (K tokens)<br> |<br>Input<br> |<br>Cached input<br> |<br>Output<br> |
|---|---|---|---|---|
|`seed-2-0-lite-260428` |<br>[0, 128]<br> |<br>$0.50<br> |<br>$0.10<br> |<br>$4.00<br> |
||<br>(128, 256]<br> |<br>$1.00<br> |<br>$0.20<br> |<br>$8.00<br> |

**Flex**

|Provider |Model ID |Prompt length (K tokens) |<br>Input<br> |<br>Cached input<br> |<br>Output<br> |
|---|---|---|---|---|---|
|ByteDance |`dola-seed-2-1-turbo-260628` |[0, 256] |<br>$0.25<br> |<br>$0.10<br> |<br>$1.25<br> |
||`seed-2-0-pro-260328` |[0, 128] |<br>$0.25<br> |<br>$0.10<br> |<br>$1.50<br> |
|||(128, 256] |<br>$0.50<br> |<br>$0.20<br> |<br>$3.00<br> |
||`seed-2-0-lite-260428` |[0, 128] |<br>$0.125<br> |<br>$0.05<br> |<br>$1.00<br> |
|||(128, 256] |<br>$0.25<br> |<br>$0.10<br> |<br>$2.00<br> |
||`seed-2-0-mini-260428` |[0, 128] |<br>$0.05<br> |<br>$0.02<br> |<br>$0.20<br> |
|||(128, 256] |<br>$0.10<br> |<br>$0.04<br> |<br>$0.40<br> |
|DeepSeek |`deepseek-v4-pro-ga-260813` |Not applicable |<br>$0.66<br> |<br>$0.044<br> |<br>$1.98<br> |
||`deepseek-v4-1-flash-260910` |Not applicable |<br>$0.15<br> |<br>$0.003<br> |<br>$0.60<br> |
||`deepseek-v4-flash-ga-260731` |Not applicable |<br>$0.22<br> |<br>$0.014<br> |<br>$0.66<br> |

**Batch**

|Provider |Model ID |Prompt length (K tokens) |<br>Input<br> |<br>Cached input<br> |<br>Output<br> |
|---|---|---|---|---|---|
|ByteDance |`seed-2-0-lite-260428` |[0, 128] |<br>$0.125<br> |<br>$0.05<br> |<br>$1.00<br> |
|||(128, 256] |<br>$0.25<br> |<br>$0.10<br> |<br>$2.00<br> |
||`seed-2-0-mini-260428` |[0, 128] |<br>$0.05<br> |<br>$0.02<br> |<br>$0.20<br> |
|||(128, 256] |<br>$0.10<br> |<br>$0.04<br> |<br>$0.40<br> |
|DeepSeek |`deepseek-v4-pro-ga-260813` |Not applicable |<br>$0.66<br> |<br>$0.044<br> |<br>$1.98<br> |
||`deepseek-v4-1-flash-economy-261017` |Not applicable |<br>$0.12<br> |<br>$0.002<br> |<br>$0.48<br> |
||`deepseek-v4-1-flash-260910` |Not applicable |<br>$0.15<br> |<br>$0.003<br> |<br>$0.60<br> |
||`deepseek-v4-flash-260425` |Not applicable |<br>$0.22<br> |<br>$0.014<br> |<br>$0.66<br> |
||`deepseek-v4-flash-ga-260731` |Not applicable |<br>$0.22<br> |<br>$0.014<br> |<br>$0.66<br> |
||`deepseek-v4-pro-260425` |Not applicable |<br>$0.66<br> |<br>$0.044<br> |<br>$1.98<br> |

#### Audio input

Audio input prices are listed by inference tier below. Output token prices are listed in the tables above.

**Standard**

|Model ID |<br>Prompt length (K tokens)<br> |<br>Input<br> |<br>Cached input<br> |
|---|---|---|---|
|`seed-2-0-lite-260428` |<br>[0, 128]<br> |<br>$3.75<br> |<br>$0.75<br> |
||<br>(128, 256]<br> |<br>$7.50<br> |<br>$1.50<br> |
|`seed-2-0-mini-260428` |<br>[0, 128]<br> |<br>$1.50<br> |<br>$0.30<br> |
||<br>(128, 256]<br> |<br>$3.00<br> |<br>$0.60<br> |

**Fast**

|Model ID |<br>Prompt length (K tokens)<br> |<br>Input<br> |<br>Cached input<br> |
|---|---|---|---|
|`seed-2-0-lite-260428` |<br>[0, 128]<br> |<br>$7.50<br> |<br>$1.50<br> |
||<br>(128, 256]<br> |<br>$15.00<br> |<br>$3.00<br> |

**Flex**

|Model ID |<br>Prompt length (K tokens)<br> |<br>Input<br> |<br>Cached input<br> |
|---|---|---|---|
|`seed-2-0-lite-260428` |<br>[0, 128]<br> |<br>$1.875<br> |<br>$0.75<br> |
||<br>(128, 256]<br> |<br>$3.75<br> |<br>$1.50<br> |
|`seed-2-0-mini-260428` |<br>[0, 128]<br> |<br>$0.75<br> |<br>$0.30<br> |
||<br>(128, 256]<br> |<br>$1.50<br> |<br>$0.60<br> |

### Billing rules

* **Standard:**  `Cost = Input unit price × input tokens + Cached input unit price × cached input tokens + Cache-storage unit price × cache-storage tokens × duration + Output unit price × output tokens`

* **Flex:**  Input and output prices are approximately 50% of Standard prices. Cached input prices are the same as Standard prices. Flex supports implicit caching only, with no cache\-storage fee.

* **Batch:**  `Cost = Input unit price × input tokens + Cached input unit price × cached input tokens + Output unit price × output tokens`. Some models support transparent prefix caching without additional configuration.

* **Tiered billing:**  For models with prompt\-length tiers, prices are determined by the prompt length of each request.

### Billing examples

A request to `seed-2-0-lite-260428` with 200K input tokens and 14K output tokens uses the (128, 256]K pricing tier.

## Video generation models

### Pricing

> **Tip**

> Video pricing is determined by both the **token rate** and **token consumption**. Under otherwise identical conditions:

* > A video generated at a higher resolution costs more than one generated at a lower resolution.

* > A video generated with video input costs more than one generated without video input.

> You can use the [Seedance\-2.0 Series Pricing Calculator](https://bytedance.larkoffice.com/share/base/form/shrcnIHSU1yg0GtzCX4pyW3g3yb) and [Seedance\-2.5 Series Pricing Calculator](https://bytedance.larkoffice.com/share/base/form/shrcnIYBa28VajWRTpAPEwR4icf) to estimate the cost of each video.

**Input without video**

|Model |<br>Online inference<br> ||||<br>Offline inference<br> |
|---|---|---|---|---|---|
| |<br>480p<br> |<br>720p<br> |<br>1080p<br> |<br>4K<br> | |
|dreamina\-seedance\-2\-6\-261215 |<br>Not supported<br> |<br>$11.30<br> |<br>$12.40<br> |<br>$5.00<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-6\-flash\-261215 |<br>Not supported<br> |<br>$7.40<br> |<br>$8.20<br> |<br>Not supported<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-5\-flash\-261115 |<br>$7.00<br> |<br>$7.00<br> |<br>Not supported<br> |<br>Not supported<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-5\-260628 |<br>$10.70<br> |<br>$10.70<br> |<br>$11.70<br> |<br>$4.70<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-0\-260128 |<br>$7.00<br> |<br>$7.00<br> |<br>$7.70<br> |<br>$4.00<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-0\-fast\-260128 |<br>$5.60<br> |<br>$5.60<br> |<br>Not supported<br> |<br>Not supported<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-0\-mini\-260615 |<br>$3.50<br> |<br>$3.50<br> |<br>Not supported<br> |<br>Not supported<br> |<br>Not supported<br> |
|seedance\-1\-0\-pro\-250528 |<br>$2.50<br> |<br>$2.50<br> |<br>Not supported<br> |<br>Not supported<br> |<br>$1.25<br> |
|seedance\-1\-0\-pro\-fast\-251015 |<br>$1<br> |<br>$1<br> |<br>Not supported<br> |<br>Not supported<br> |<br>$0.50<br> |

**Input with video**

|Model |<br>Online inference<br> ||||<br>Offline inference<br> |
|---|---|---|---|---|---|
| |<br>480p<br> |<br>720p<br> |<br>1080p<br> |<br>4K<br> | |
|dreamina\-seedance\-2\-6\-261215 |<br>Not supported<br> |<br>$6.80<br> |<br>$7.40<br> |<br>$3.10<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-6\-flash\-261215 |<br>Not supported<br> |<br>$4.50<br> |<br>$5.00<br> |<br>Not supported<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-5\-flash\-261115 |<br>$4.30<br> |<br>$4.30<br> |<br>Not supported<br> |<br>Not supported<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-5\-260628 |<br>$6.40<br> |<br>$6.40<br> |<br>$7.00<br> |<br>$2.90<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-0\-260128 |<br>$4.30<br> |<br>$4.30<br> |<br>$4.70<br> |<br>$2.40<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-0\-fast\-260128 |<br>$3.30<br> |<br>$3.30<br> |<br>Not supported<br> |<br>Not supported<br> |<br>Not supported<br> |
|dreamina\-seedance\-2\-0\-mini\-260615 |<br>$2.10<br> |<br>$2.10<br> |<br>Not supported<br> |<br>Not supported<br> |<br>Not supported<br> |

### Billing rules

* You are only charged for successfully generated videos. No fee is charged if generation fails due to reasons such as content moderation.

* **Estimated video price:**  `Token unit price × token consumption`

* **Estimated token consumption:**  `(Input video duration + output video duration) × output video width × output video height × output video frame rate / 1024`

* Some models support Draft mode:

   * Dreamina\-Seedance\-2.5 generates Draft videos at a fixed 480p resolution. The token consumption and token rate are the same as normal 480p videos.

   * Seedance\-1.5\-pro uses the following formula: `Draft video token consumption = Estimated normal video token consumption × conversion factor`. The conversion factor is 0.7 for silent videos and 0.6 for videos with audio.

* Token consumption values are estimates. Actual consumption is determined by `usage.completion_tokens` in the API response.

> **Minimum token consumption**

> For the Dreamina\-Seedance\-2.0 series and Dreamina\-Seedance\-2.5 series, minimum token consumption applies when the input includes video:

* > If estimated token consumption is below the minimum, the video is billed at the minimum token consumption.

* > The minimum depends on resolution, aspect ratio, and output duration. Check the [Dreamina\-Seedance\-2.0 series minimum token consumption table](https://bytedance.larkoffice.com/wiki/H0fUwHPxtiHayOk6CVpcZzKqnHJ?table=tblnV1KjhYJO12Zh&view=vewWPcN5zJ) or [Dreamina\-Seedance\-2.5 minimum token consumption table](https://bytedance.larkoffice.com/wiki/H0fUwHPxtiHayOk6CVpcZzKqnHJ?table=tblTUnmKaxBSqpU7&view=vewpCgsiHf).

### Billing examples

The following estimated prices illustrate typical input and output specifications.

#### Dreamina\-Seedance\-2.6 series

**Input without video**

|Resolution |480p |720p |1080p |4K |
|---|---|---|---|---|
|Aspect ratio |16:9 |16:9 |16:9 |16:9 |
|Output video duration (seconds) |5 |5 |5 |5 |
|Dreamina\-Seedance\-2.6 |Not supported |* $1.220 per video<br><br>* $0.244 per second |* $3.013 per video<br><br>* $0.603 per second |* $4.860 per video<br><br>* $0.972 per second |
|Dreamina\-Seedance\-2.6\-flash |Not supported |* $0.799 per video<br><br>* $0.160 per second |* $1.993 per video<br><br>* $0.399 per second |Not supported |

**Input with video**

|Resolution |480p |720p |1080p |4K |
|---|---|---|---|---|
|Aspect ratio |16:9 |16:9 |16:9 |16:9 |
|Input duration (seconds) |2\-30 |2\-30 |2\-30 |2\-30 |
|Output duration (seconds) |5 |5 |5 |5 |
|Dreamina\-Seedance\-2.6 |Not supported |$1.322\-$5.141<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |$3.237\-$12.587<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |$5.424\-$21.092<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |
|Dreamina\-Seedance\-2.6\-flash |Not supported |$0.875\-$3.402<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |$2.187\-$8.505<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |Not supported |

#### Dreamina\-Seedance\-2.5 series

**Input without video**

|Resolution |480p |720p |1080p |4K |
|---|---|---|---|---|
|Aspect ratio |16:9 |16:9 |16:9 |16:9 |
|Output video duration (seconds) |5 |5 |5 |5 |
|Dreamina\-Seedance\-2.5 |* $0.514 per video<br><br>* $0.103 per second |* $1.156 per video<br><br>* $0.231 per second |* $2.843 per video<br><br>* $0.569 per second |* $4.568 per video<br><br>* $0.914 per second |
|Dreamina\-Seedance\-2.5\-flash |* $0.34 per video<br><br>* $0.07 per second |* $0.76 per video<br><br>* $0.15 per second |Not supported |Not supported |

**Input with video**

|Resolution |480p |720p |1080p |4K |
|---|---|---|---|---|
|Aspect ratio |16:9 |16:9 |16:9 |16:9 |
|Input duration (seconds) |2\-30 |2\-30 |2\-30 |2\-30 |
|Output duration (seconds) |5 |5 |5 |5 |
|Dreamina\-Seedance\-2.5 |$0.553\-$2.152<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |$1.244\-$4.838<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |$3.062\-$11.907<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |$5.074\-$19.732<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |
|Dreamina\-Seedance\-2.5\-flash |$0.37\-$1.45<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |$0.84\-$3.25<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 30 seconds input |Not supported |Not supported |

#### Dreamina\-Seedance\-2.0 series

**Input without video**

|Resolution |480p |720p |1080p |4K |
|---|---|---|---|---|
|Aspect ratio |16:9 |16:9 |16:9 |16:9 |
|Output video duration (seconds) |5 |5 |5 |5 |
|Dreamina\-Seedance\-2.0 |* $0.35 per video<br><br>* $0.07 per second |* $0.76 per video<br><br>* $0.15 per second |* $1.87 per video<br><br>* $0.37 per second |* $3.89 per video<br><br>* $0.78 per second |
|Dreamina\-Seedance\-2.0\-fast |* $0.28 per video<br><br>* $0.06 per second |* $0.60 per video<br><br>* $0.12 per second |Not supported |Not supported |
|Dreamina\-Seedance\-2.0\-mini |* $0.18 per video<br><br>* $0.04 per second |* $0.38 per video<br><br>* $0.08 per second |Not supported |Not supported |

**Input with video**

|Resolution |480p |720p |1080p |4K |
|---|---|---|---|---|
|Aspect ratio |16:9 |16:9 |16:9 |16:9 |
|Input duration (seconds) |2\-15 |2\-15 |2\-15 |2\-15 |
|Output duration (seconds) |5 |5 |5 |5 |
|Dreamina\-Seedance\-2.0 |$0.39\-$0.86<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 15 seconds input |$0.84\-$1.86<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 15 seconds input |$2.06\-$4.57<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 15 seconds input |$4.20\-$9.33<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 15 seconds input |
|Dreamina\-Seedance\-2.0\-fast |$0.30\-$0.66<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 15 seconds input |$0.64\-$1.43<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 15 seconds input |Not supported |Not supported |
|Dreamina\-Seedance\-2.0\-mini |$0.19\-$0.42<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 15 seconds input |$0.41\-$0.91<br><br><br>* Lowest price: 2\-4 seconds input<br><br>* Highest price: 15 seconds input |Not supported |Not supported |

#### Seedance\-1.0\-pro

To get more estimated prices, please use the [Price Calculator - SD 1.0 Pro](https://bytedance.larkoffice.com/share/base/form/shrcna8QRuYvU0vVl1YrRxfrkvg).

|Resolution |Ratio |Long side × short side (px) |<br>Frame rate (frame/s)<br> |<br>Duration (seconds)<br> |<br>Usage (tokens)<br> |<br>Price<br> |
|---|---|---|---|---|---|---|
|480p |16:9 |864×480 |<br>24<br> |<br>5<br> |<br>48600<br> |<br>$0.12<br> |
||16:9 |864×480 |<br>24<br> |<br>10<br> |<br>97000<br> |<br>$0.24<br> |
||4:3 |736×544 |<br>24<br> |<br>5<br> |<br>46920<br> |<br>$0.12<br> |
||4:3 |736×544 |<br>24<br> |<br>10<br> |<br>93840<br> |<br>$0.23<br> |
||1:1 |640×640 |<br>24<br> |<br>5<br> |<br>48000<br> |<br>$0.12<br> |
||1:1 |640×640 |<br>24<br> |<br>10<br> |<br>96000<br> |<br>$0.24<br> |
||21:9 |960×416 |<br>24<br> |<br>5<br> |<br>46800<br> |<br>$0.12<br> |
||21:9 |960×416 |<br>24<br> |<br>10<br> |<br>93600<br> |<br>$0.23<br> |
|720p |16:9 |1248×704 |<br>24<br> |<br>5<br> |<br>102960<br> |<br>$0.26<br> |
||16:9 |1248×704 |<br>24<br> |<br>10<br> |<br>205920<br> |<br>$0.51<br> |
||4:3 |1120×832 |<br>24<br> |<br>5<br> |<br>109200<br> |<br>$0.27<br> |
||4:3 |1120×832 |<br>24<br> |<br>10<br> |<br>218400<br> |<br>$0.55<br> |
||1:1 |960×960 |<br>24<br> |<br>5<br> |<br>108000<br> |<br>$0.27<br> |
||1:1 |960×960 |<br>24<br> |<br>10<br> |<br>216000<br> |<br>$0.54<br> |
||21:9 |1504×640 |<br>24<br> |<br>5<br> |<br>112800<br> |<br>$0.28<br> |
||21:9 |1504×640 |<br>24<br> |<br>10<br> |<br>225600<br> |<br>$0.56<br> |
|1080p |16:9 |1920×1088 |<br>24<br> |<br>5<br> |<br>244800<br> |<br>$0.61<br> |
||16:9 |1920×1088 |<br>24<br> |<br>10<br> |<br>489600<br> |<br>$1.22<br> |
||4:3 |1664×1248 |<br>24<br> |<br>5<br> |<br>243360<br> |<br>$0.61<br> |
||4:3 |1664×1248 |<br>24<br> |<br>10<br> |<br>486720<br> |<br>$1.22<br> |
||1:1 |1440×1440 |<br>24<br> |<br>5<br> |<br>243000<br> |<br>$0.61<br> |
||1:1 |1440×1440 |<br>24<br> |<br>10<br> |<br>486000<br> |<br>$1.22<br> |
||21:9 |2176×928 |<br>24<br> |<br>5<br> |<br>236640<br> |<br>$0.59<br> |
||21:9 |2176×928 |<br>24<br> |<br>10<br> |<br>473280<br> |<br>$1.18<br> |

#### Seedance\-1.0\-pro\-fast

To get more estimated prices, please use the [Price Calculator - SD 1.0 Pro](https://bytedance.larkoffice.com/share/base/form/shrcna8QRuYvU0vVl1YrRxfrkvg).

|Resolution |Ratio |Long side × short side (px) |<br>Frame rate (frame/s)<br> |<br>Duration (seconds)<br> |<br>Usage (tokens)<br> |<br>Price<br> |
|---|---|---|---|---|---|---|
|480p |16:9 |864×480 |<br>24<br> |<br>5<br> |<br>48600<br> |<br>$0.05<br> |
||16:9 |864×480 |<br>24<br> |<br>10<br> |<br>97000<br> |<br>$0.10<br> |
||4:3 |736×544 |<br>24<br> |<br>5<br> |<br>46920<br> |<br>$0.05<br> |
||4:3 |736×544 |<br>24<br> |<br>10<br> |<br>93840<br> |<br>$0.09<br> |
||1:1 |640×640 |<br>24<br> |<br>5<br> |<br>48000<br> |<br>$0.05<br> |
||1:1 |640×640 |<br>24<br> |<br>10<br> |<br>96000<br> |<br>$0.10<br> |
||21:9 |960×416 |<br>24<br> |<br>5<br> |<br>46800<br> |<br>$0.05<br> |
||21:9 |960×416 |<br>24<br> |<br>10<br> |<br>93600<br> |<br>$0.09<br> |
|720p |16:9 |1248×704 |<br>24<br> |<br>5<br> |<br>102960<br> |<br>$0.10<br> |
||16:9 |1248×704 |<br>24<br> |<br>10<br> |<br>205920<br> |<br>$0.21<br> |
||4:3 |1120×832 |<br>24<br> |<br>5<br> |<br>109200<br> |<br>$0.11<br> |
||4:3 |1120×832 |<br>24<br> |<br>10<br> |<br>218400<br> |<br>$0.22<br> |
||1:1 |960×960 |<br>24<br> |<br>5<br> |<br>108000<br> |<br>$0.11<br> |
||1:1 |960×960 |<br>24<br> |<br>10<br> |<br>216000<br> |<br>$0.22<br> |
||21:9 |1504×640 |<br>24<br> |<br>5<br> |<br>112800<br> |<br>$0.11<br> |
||21:9 |1504×640 |<br>24<br> |<br>10<br> |<br>225600<br> |<br>$0.23<br> |
|1080p |16:9 |1920×1088 |<br>24<br> |<br>5<br> |<br>244800<br> |<br>$0.24<br> |
||16:9 |1920×1088 |<br>24<br> |<br>10<br> |<br>489600<br> |<br>$0.49<br> |
||4:3 |1664×1248 |<br>24<br> |<br>5<br> |<br>243360<br> |<br>$0.24<br> |
||4:3 |1664×1248 |<br>24<br> |<br>10<br> |<br>486720<br> |<br>$0.49<br> |
||1:1 |1440×1440 |<br>24<br> |<br>5<br> |<br>243000<br> |<br>$0.24<br> |
||1:1 |1440×1440 |<br>24<br> |<br>10<br> |<br>486000<br> |<br>$0.49<br> |
||21:9 |2176×928 |<br>24<br> |<br>5<br> |<br>236640<br> |<br>$0.24<br> |
||21:9 |2176×928 |<br>24<br> |<br>10<br> |<br>473280<br> |<br>$0.47<br> |

## Image generation models

### Pricing

|Model ID |Input image |Output image |
|---|---|---|
|`dola-seedream-5-5-261028` |$0.008 |* 921,600 ≤ P ≤ 1536² × 1.05² (2,601,123.84): $0.020<br><br>* 1536² × 1.05² (2,601,123.84) < P ≤ 2048² × 1.05² (4,624,220.16): $0.035<br><br>* 2048² × 1.05² (4,624,220.16) < P ≤ 2880² (8,294,400): $0.079 |
|`dola-seedream-5-0-pro-260628` |* First image: Free<br><br>* From the second image: $0.003<br><br>> Pricing varies by image generation scenario. |* Single\-image generation:<br><br>   * P ≤ 2.61 million (1.5K or lower): $0.045<br><br>   * P \> 2.61 million (higher than 1.5K): $0.09<br><br>* Layer decomposition:<br><br>   * P ≤ 2.61 million (1.5K or lower): $0.0225<br><br>   * P \> 2.61 million (higher than 1.5K): $0.045 |
|`dola-seedream-5-0-flash-260915` |Free |$0.018 |
|`seedream-5-0-lite-260128` |Free |$0.035 |
|`seedream-4-5-251128` |Free |$0.04 |
|`seedream-4-0-250828` |Free |$0.03 |
|`seededit-3-0-i2i-250628` |Free |$0.03 |

Billing formula: `Cost per request = Σ (each input image × input image unit price) + Σ (each output image × output image unit price at the applicable tier)`

### Billing rules

* Images that are not successfully output due to reasons such as content moderation are not billed.

* In Seedream\-5.5 and Seedream\-5.0\-pro layer decomposition, each layer in a single request may fall into a different resolution tier and is billed based on the actual generated output.

* For Seedream\-5.0\-lite, Seedream\-4.5, and Seedream\-4.0, sequential image generation is billed based on the actual number of generated images.

## Audio generation models

### Pricing

|Model name |Task type |<br>Output unit price (per minute)<br> |
|---|---|---|
|Dola\-Seed\-Audio\-1.5 |Text\-to\-audio |<br>$0.15<br> |
||Multimodal reference\-to\-audio (input without video) |<br>$0.15<br> |
||Multimodal reference\-to\-audio (input with video) |<br>$0.90<br> |
||Video translation and dubbing |<br>$0.60<br> |
||Audio track separation |<br>$0.05<br> |

### Billing rules

* Multimodal reference\-to\-audio and video translation and dubbing: `total cost = unit price × output audio duration`.

* Audio track separation: `total cost = unit price × number of tracks × duration of each track`. For example, a 1\-minute input split into three 1\-minute tracks is billed as 3 minutes. Note that a composite track counts as one output track and is billed by its own duration, regardless of how many audio categories it contains.

* Billable audio usage is based on `usage.duration_ms` in the response, which represents the duration of the model's original audio output.

   * Adjusting the speed does not affect the billable duration. For example, if the model originally generates one minute of audio and the request is made at 2× speed, the actual output audio is 0.5 minutes, but billing is still based on one minute.

   * The billable duration is the actual seconds converted from `usage.duration_ms`, without rounding up to the next full minute. For example, 1 minute 30 seconds of text\-to\-audio output is billed as 90 seconds, not 2 minutes.

* For video translation and dubbing tasks and audio and video reference (video dubbing, TAV2A) tasks, the output audio duration matches the input video duration (for example, a 64\-second input video yields 64 seconds of audio).

* Audio that is not successfully generated due to content moderation or similar reasons is not billed.

## 3D generation models

### Pricing

|Provider |Model ID |Generation mode |<br>Price<br> |Calculation formula |
|---|---|---|---|---|
|Deemos |`hyper3d-gen2-260112` |* White model<br><br>* Textured model<br><br>* PBR material model<br><br>* Textured PBR material model |<br>$0.399<br> |30K tokens per call × $0.0133 per K tokens |
|Hitem3D |`hitem3d-2-0-251223` |Standard white model |<br>$0.8<br> |40K tokens per call × $0.020 per K tokens |
|||Standard textured model |<br>$1.4<br> |70K tokens per call × $0.020 per K tokens |
|||High\-precision white model |<br>$1.2<br> |60K tokens per call × $0.020 per K tokens |
|||High\-precision textured model |<br>$1.8<br> |90K tokens per call × $0.020 per K tokens |

### Billing rules

Billing is based on the number of successfully output 3D files.

## Embedding models

### Pricing

Input, including images, is converted into tokens for billing.

|Model |Service type |<br>Unit price<br> |<br>Free quota<br> |
|`Skylark-Embedding-Vision`<br><br>^^ |Image input<br><br>Text input |<br>$0.325<br><br><br><br>$0.125<br> |<br>500K tokens<br> |
|---|---|---|---|

### Billing rules

* **Billing formula:**  `Inference cost = Text input unit price × text tokens + Image input unit price × image tokens`

* **Image tokens:**  `(width in px × height in px) / 784`, up to 1,312 tokens per image.

## Model unit

### Pricing

You can flexibly combine **Postpaid (hourly)**  and **Prepaid (monthly)**  billing options.

The platform also provides a [Model Unit Calculator](https://ai.byteplus.com/ark/region:ap-southeast-1/endpoint/create) (available on the order page after login) to help you estimate the required machine types and quantities. It is strongly recommended to perform stress testing with real business traffic to accurately determine the appropriate machine specifications and capacity.

For more information about how to choose a plan, see [What are the differences between model units of different machine types? How to choose a machine type?](modelark-faq.md#112a7e97)

> **Tip**

> This is a Beta capability only open to invited users. To use it, submit [a test application ticket](https://console.byteplus.com/workorder/create?step=2&SubProductID=P00001514).

|Machine type |Billing method |<br>Price per unit<br> |
|---|---|---|
|Flavor\-A |Postpaid (hourly)<br><br>Prepaid (monthly) |<br>$4.20<br><br><br><br>$2,800.00<br> |
|Flavor\-C |Postpaid (hourly)<br><br>Prepaid (monthly) |<br>$1.80<br><br><br><br>$1,300.00<br> |

### Billing rules

Model units are billed based on the selected machine type and usage duration, and pricing is independent of the model itself.

## Managed Agents

### Pricing

Billing is calculated as the sum of three items: Tokens actually consumed during agent operation, agent runtime duration, and number of tool calls.

|Billing item |Meaning |Billing rules |Unit price |
|---|---|---|---|
|Model invocation |Fees incurred by the agent invoking the model. |Postpaid based on token usage. The unit price is subject to the actually invoked model. Only Standard inference is supported. Bills are generated hourly. |See the **Standard** tab under [Large language models](https://docs.byteplus.com/en/docs/178/121377#large-language-models) |
|Agent runtime |The cloud\-isolated sandbox of the agent. It is used to execute code, read and write files, and run command line tools within a session, and is automatically reclaimed after the session ends. |Billing only applies when the session status is `running`. No billing applies when the status is `idle` (waiting for the user's next message or tool confirmation), `rescheduling`, or `terminated`. Runtime is accurate to the second, and bills are generated hourly. |$0.08/hour |
|Tool calling |Fees incurred by the agent invoking tools. Currently supported tools include `web_search` (real\-time internet search, returns web page titles, abstracts, and links) and `web_fetch` (web content crawling, returns body Markdown or refined text). |Billed based on the actual number of invocations by the agent, with bills generated hourly. |* `web_search`: $0.006/request<br><br>* `web_fetch`: Free for a limited time |

### Billing rules

Billing formula: `Managed Agents fee = Model invocation fee + agent runtime fee + tool calling fee`

## Copyrighted IP

Videos generated with copyrighted IPs are billed based on output duration. Unit prices vary by IP. For specific pricing information, see [ModelArk Model Playground](https://ai.byteplus.com/ark/region:ap-southeast-1/experience/gen_video?model=dreamina-seedance-2-5-260628).

For a video generation task that uses copyrighted IPs, calculate the copyright fee for each input IP based on its unit price and the video duration in seconds, and then add the fees together:

`Copyright fee for one video = Sum of (unit price for each input IP × video duration in seconds)`

* [Video generation model pricing](https://docs.byteplus.com/en/docs/178/121377#video-generation-models)

* [Copyrighted IP video generation tutorial](generate-copyright-video.md)

## Coding Plan

### Pricing

|Plan |<br>Subscription duration<br> |<br>Price<br> |
|---|---|---|
|Lite |<br>1 month<br><br><br><br>3 months<br> |<br>$10<br><br><br><br>$30<br> |
|Pro |<br>1 month<br><br><br><br>3 months<br> |<br>$50<br><br><br><br>$150<br> |

For plan information and special offers, see [Subscription overview](coding-plan-personal-plan-overview.md).

## Rate limits

The call limits for each model are requests per minute (RPM) and tokens per minute (TPM). You can go to the [Model activation](https://ai.byteplus.com/ark/region:ap-southeast-1/openManagement) page to view the limits of each account and all its sub\-accounts.

To increase your limits, submit a request on the console.

## Billing notes

* An account is considered in arrears when its balance becomes insufficient or falls below zero.

* If an account stays in arrears for 2 hours, the model services will be suspended. Services will resume once the account has been recharged. Please make sure that all outstanding bills are paid on time to avoid any unexpected service interruption.
