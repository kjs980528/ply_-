# 3D2Blender 복원 결과 (.ply)

Blender: File → Import → Stanford PLY. 단위는 미터(ARCore 좌표, y축이 위).

## 2026-12-07

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `key_flat_arcore_pi3x.ply` | 자동차 키 (눕힘) | ARCore 위치 + SIFT 위치 보정 + Pi3X 깊이 + TSDF (COLMAP 없음) | COLMAP 점 3mm 이내 93~97% |
| `key_standing_arcore_pi3x.ply` | 자동차 키 (세움) | 같은 방법 | 3mm 이내 64~75%, 전체 높이 복원 |
| `mouse_server_auto.ply` | 마우스 | 녹화 후 PC 서버 자동 복원 (같은 방법) | 품질 나쁨: 위치 보정이 카메라를 크게 옮김 |
| `key_flat_colmap_reference.ply` | 자동차 키 (눕힘) | COLMAP (마스크 없음) Poisson 메시 | 비교 기준. COLMAP 좌표계라 크기·위치가 다른 파일과 다름 |
