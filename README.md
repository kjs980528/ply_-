# 3D2Blender 복원 결과 (.ply)

Blender에서 여는 법:
- `.ply`: File → Import → Stanford PLY. 꼭짓점 색만 있음.
- `.glb`: File → Import → glTF 2.0. **사진 텍스처가 파일 안에 들어 있음.** 뷰포트를 Material Preview로 바꾸면 보임.
- `.obj`: File → Import → Wavefront OBJ. 같은 이름의 `.mtl`, `_texture.jpg`가 같은 폴더에 있어야 텍스처가 붙음.

단위와 좌표:
- **ARCore 방식**(`_arcore`): 미터 단위 실제 크기, y축이 위.
- **COLMAP 방식**(`_colmap`): 크기는 임의 단위. 2026-12-09의 `_upright` 파일은 바닥(종이) 평면을 y=0, y축을 위로 맞춤. 나머지 COLMAP 파일은 COLMAP 좌표계 그대로라 기울어져 있음.
- `_overlay.jpg`: 복원한 메시를 사진 위에 겹친 그림. `_turntable.jpg`, `_views.jpg`: 여러 방향에서 렌더한 그림.

## 2026-12-07

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `key_flat_arcore_pi3x.ply` | 자동차 키 (눕힘) | ARCore 위치 + SIFT 위치 보정 + Pi3X 깊이 + TSDF (COLMAP 없음) | COLMAP 점 3mm 이내 93~97% |
| `key_standing_arcore_pi3x.ply` | 자동차 키 (세움) | 같은 방법 | 3mm 이내 64~75%, 전체 높이 복원 |
| `mouse_server_auto.ply` | 마우스 | 녹화 후 PC 서버 자동 복원 (같은 방법) | 품질 나쁨: 위치 보정이 카메라를 크게 옮김 |
| `key_flat_colmap_reference.ply` | 자동차 키 (눕힘) | COLMAP (마스크 없음) Poisson 메시 | 비교 기준. COLMAP 좌표계라 크기·위치가 다른 파일과 다름 |

## 2026-12-08

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `mouse_whiteboard_arcore.ply` | 마우스 (흰 보드 위) | ARCore 녹화 → PC 자동 복원 (위치 보정 + Pi3X + TSDF) | 깊이 배율을 물체 근처 점으로만 계산하도록 고친 뒤. TSDF 두께 9mm(자동) |

## 2026-12-09

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `mouse_bed_arcore.ply` | 마우스 + 충전독 (침대 위 종이) | ARCore 방식 | TSDF 두께 자동 3.7mm |
| `mouse_desk_arcore.ply` | 마우스 + 충전독 (책상 위 인쇄 종이) | ARCore 방식 | 7.6×8.2×11.3cm, 108/108장, 떨어진 종이 띠 제거. 가장 잘 나온 AR 결과 |
| `robot_arcore.ply` | 로봇 피규어 (인쇄 종이 + 상자) | ARCore 방식 | 디테일이 COLMAP보다 많이 죽음 |
| `robot_colmap_medium.ply` | 로봇 피규어 | COLMAP medium, Poisson 10 | 124/124장, 재투영 0.92px, 13분 |
| `robot_colmap_high_poisson11.ply` | 로봇 피규어 | COLMAP high(원본 해상도) + Poisson 11 | 면 143k. 고밀도 계산에 69분 |
| `robot_colmap_high_refine_texture.obj` (+ `.mtl`, `_texture.jpg`) | 로봇 피규어 | 위 high 결과 + OpenMVS 메시 정밀화 + 사진 텍스처 (수동 실행) | 면 150k. `_views.jpg` 참고 |
| `robot_colmap_medium_refine_texture_p11_bad.glb` | 로봇 피규어 | COLMAP medium + Poisson 11 + 정밀화 + 텍스처 (서버) | **실패 사례:** medium에 Poisson 11을 쓰면 안쪽 겹 표면 때문에 텍스처가 주황(어떤 사진에도 안 보인 면)으로 망가짐. 정렬도 1차 버전이라 기울어짐 |
| `robot_colmap_medium_texture_upright.glb` (+ `.ply`) | 로봇 피규어 | COLMAP medium + 사진 텍스처 + 바닥 기준 정렬 (서버, 최종 방식) | **추천.** 12분. 바닥 평면 기준으로 세움 |

## 2026-12-12

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `optimus_v2_colmap_sam_floorcut.glb` | 옵티머스 피규어 | V23D 앱 녹화 → PC 서버: SAM 2 물체 마스크 + 가까운 사진끼리 매칭 + COLMAP medium + OpenMVS 정밀화(절반 해상도)·사진 텍스처 + 바닥 종이 잘라내기 | **추천, 발표 자료에 쓴 모델.** 143/144장, 면 53만, 약 15.7×10.5×31.2 cm. 매칭 11.7분, 전체 54.5분(그때 특징 추출이 다른 프로그램 탓에 22분으로 느렸음). `_views.jpg` 참고 |
| `sazabi_v2_colmap_sam.glb` | 사자비 프라모델 | 기존 녹화(사자비 v2)에 SAM 2 마스크를 처음 적용 + COLMAP + 정밀화·텍스처 | 32/40장, 면 6.6만, 8.7분. 바닥 평면을 못 찾아 정렬·종이 잘라내기가 안 됨(설명서 종이 일부 남음). `_views.jpg` 참고 |

## 2026-12-13 (발표 자료)

| 파일 | 내용 | 비고 |
|---|---|---|
| `V23D_기획서_v5.pptx` | 발표 PPT 5장 (제목, 목적, 개발 내용, 활용, 시장성) | 비전 AI 파운데이션 모델 활용 프로젝트 기획서. 2026-12-14 발표 |
| `V23D_발표대본.md` | 위 PPT의 발표 대본 (약 5분) | 「 」는 화면에서 가리킬 곳 |
