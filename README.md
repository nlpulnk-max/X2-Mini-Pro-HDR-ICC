# X2 Mini Pro HDR ICC · PQ Baseline R1

[Download ICC](./X2-Mini-Pro-HDR-PQ-Baseline-R1.icc?raw=true) · [한국어 안내](#한국어-안내) · [SHA-256](./SHA256.txt)

This experimental Windows HDR profile targets elevated near-black luminance on one X2 Mini Pro display. It uses the same 1,024-point MHC2 lookup table for red, green and blue to adjust the grayscale response toward the ST 2084 PQ target.

## Calibration notes

- The original ColorDisplay STUDIO profile was the starting point. The display was measured at 1920 × 1200 in 10-bit HDR using scRGB output.
- The correction uses 137 measured steps for 10-bit video-range PQ codes 64–200 and measurements from a 10% window for codes 201–327.
- The correction tapers back to the original response by approximately 18.53 cd/m².

The result has not been fully verified after application, especially between codes 70 and 71. Panel variation and Windows or GPU settings can affect the outcome. Keep the original profile so you can switch back. If you try this profile, compare shadow detail with the original and remeasure where possible.

PS.X2-Mini-Pro-MHC2-PQ-Upper-Edge-Dark.icc
Custom MHC2 ICC profile for the X2 Mini Pro OLED display, based on measured HDR EOTF data.
Designed to improve ST 2084 PQ tracking by aligning the upper edges of near-black luminance steps with the reference curve, favoring slightly darker shadow reproduction.
This profile improves PQ tracking within the panel's inherent near-black luminance limitations.


걍 메모야



## 한국어 안내

[ICC 다운로드](./X2-Mini-Pro-HDR-PQ-Baseline-R1.icc?raw=true) · [파일 무결성 확인](./SHA256.txt)

X2 Mini Pro 한 대에서 어두운 회색이 ST 2084 PQ 목표보다 밝게 표현되는 현상을 줄이기 위해 만든 실험용 Windows HDR 프로파일입니다. RGB 각 채널에 같은 1,024포인트 MHC2 보정 곡선을 적용했습니다.

- ColorDisplay STUDIO에서 만든 최초 프로파일을 기준으로 작업했습니다. 측정 조건은 1920 × 1200, 10비트 HDR, scRGB 출력입니다.
- 10비트 비디오 범위 PQ 코드 64~200은 137단계 실측값을, 코드 201~327은 10% 창 실측값을 사용했습니다.
- 약 18.53 nit부터 최초 프로파일의 응답을 유지하도록 설계했습니다.

적용 후의 정확도는 아직 충분히 검증되지 않았습니다. 특히 코드 70과 71 사이의 미세한 밝기 변화는 추가 확인이 필요합니다. 패널 편차와 Windows 및 GPU 설정에 따라 결과가 달라질 수 있습니다. 기존 프로파일을 보관하고 적용 전후의 암부 계조를 비교하세요.

ps.X2-Mini-Pro-MHC2-PQ-Upper-Edge-Dark.icc
실측한 HDR EOTF 데이터를 기반으로 제작한 X2 Mini Pro OLED 디스플레이 전용 맞춤형 MHC2 ICC 프로파일입니다.
암부 휘도 계단의 상단을 기준 곡선에 맞춰 ST 2084 PQ 추종성을 개선하도록 설계했으며, 암부가 약간 더 어둡게 표현되는 방향으로 보정했습니다.
이 프로파일은 패널이 가진 고유한 암부 휘도 표현의 한계 내에서 PQ 추종성을 개선합니다.
