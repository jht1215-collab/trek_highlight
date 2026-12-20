# AI 장면 추천 파일

트래킹 하이라이트 메이커가 [AI 받기]를 누를 때 내려받는 파일이에요. 모두 PC 안에서만 실행돼요.

| 파일 | 내용 | 라이선스 |
|---|---|---|
| clip_b32_visual_int8.onnx | OpenAI CLIP ViT-B/32 이미지 인코더 (ONNX 변환 · int8 압축) | MIT (OpenAI) |
| face_detection_yunet_2023mar.onnx | YuNet 얼굴 찾기 (OpenCV Zoo) | MIT |
| face_recognition_sface_2021dec.onnx | SFace 얼굴 인식 (OpenCV Zoo) | Apache-2.0 |
| onnxruntime-1.32.0-win64.zip | ONNX Runtime 1.32.0 (Microsoft) + Visual C++ 런타임 DLL 2개 | MIT · Microsoft 재배포 조건 |
| depth_anything_v2_small_int8.onnx | Depth Anything V2 Small 깊이 추정 (ONNX 변환 · int8 압축, 사진 3D 효과용) | Apache-2.0 |
| license_plate_detection_lpd_yunet_2023mar.onnx | LPD_YuNet 차 번호판 찾기 (OpenCV Zoo, 개인정보 가리기용) | Apache-2.0 |

각 라이선스 전문은 프로그램의 [오픈소스 라이선스 · SBOM] 화면에서 볼 수 있어요.

## 그래픽카드용 AI (ai_gpu.json)
- `clip_b32_visual_fp16.onnx` (조각 `.p0`, `.p1` 을 이어 붙임): OpenAI CLIP ViT-B/32 이미지 부분, fp16 변환. MIT License.
- `onnxruntime-dml-1.24.4-win64.zip`: ONNX Runtime + DirectML (Microsoft, MIT License). Windows 그래픽카드로 AI 를 돌릴 때만 받음.
