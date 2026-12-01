# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion XL base 1.0 (`stabilityai/stable-diffusion-xl-base-1.0`, bản fp16, giấy phép CreativeML Open RAIL++-M), thư viện diffusers 0.42.1, chạy trên Google Colab T4. Bộ lấy mẫu DPM-Solver++ (Karras), 30 bước, CFG 6,5. Sinh ở 1344×768, cắt về 16:9 rồi thu còn 960×540 cho bằng ảnh CARLA. Không chỉnh sửa ảnh sau khi sinh.
- Prompt (ghi các prompt đã dùng): 5 nhóm, mỗi nhóm 3 prompt, mỗi prompt 4 ảnh. Prompt `p1` của bốn nhóm G2–G5 gần như theo gợi ý trong SCENARIO.md (thêm `realistic`, G2 thêm `the road`), G1 `p1` viết lại dựa trên gợi ý; `p2` và `p3` tự viết. Seed = 170000 + nhóm×1000 + prompt×100 + k, với k = 0…3.

  | Mã    | Prompt                                                                                                                                                                              | Giữ/sinh |
  | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------: |
  | g1-p1 | dashcam photo from a moving car, Vietnamese residential street, a child stepping out from behind a parked city bus, daytime, realistic                                              |      1/4 |
  | g1-p2 | dashcam photo, front of a stopped bus on the right side of a Vietnamese street, one small child with a school backpack walking out in front of the bus, overcast morning, realistic |      3/4 |
  | g1-p3 | wide angle dashcam photo, Hanoi suburb road, parked bus at the curb, a young boy running onto the road beside the bus, a car ahead, afternoon, realistic                            |      1/4 |
  | g2-p1 | dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing the road, wet road reflections, realistic                                                                     |      0/4 |
  | g2-p2 | dashcam photo at night in heavy rain, a person with an umbrella crossing in front of the car, Vietnamese street, headlights and neon reflections on wet asphalt, realistic          |      1/4 |
  | g2-p3 | dashcam photo, rainy night in Ho Chi Minh City, two pedestrians in raincoats on a crosswalk, cars and a bus with headlights, rain streaks, realistic                                |      4/4 |
  | g3-p1 | dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime, realistic                                                                                             |      1/4 |
  | g3-p2 | dashcam photo driving through a narrow Hanoi lane with tube houses and hanging cables, a parked white car, three pedestrians, sunny day, realistic                                  |      0/4 |
  | g3-p3 | dashcam photo, tight alley in Ho Chi Minh City, parked van, street vendor and people walking toward the camera, morning light, realistic                                            |      4/4 |
  | g4-p1 | dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside, realistic                                                                                      |      1/4 |
  | g4-p2 | dashcam photo, foggy mountain road in northern Vietnam, a bus ahead with tail lights on, a person walking on the road shoulder, low visibility, realistic                           |      1/4 |
  | g4-p3 | dashcam photo facing the low sun, strong backlight glare, Vietnamese city road, silhouettes of a pedestrian, cars and a bus, realistic                                              |      3/4 |
  | g5-p1 | dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, realistic                                                                                     |      1/4 |
  | g5-p2 | dashcam photo, evening traffic jam in Hanoi, a city bus and cars in front, people on motorbikes, pedestrians on the sidewalk, realistic                                             |      2/4 |
  | g5-p3 | dashcam photo, Ho Chi Minh City intersection at rush hour, one bus, several cars, motorbike riders, pedestrians crossing, late afternoon, realistic                                 |      2/4 |

  Negative prompt dùng chung: `illustration, painting, cartoon, 3d render, cgi, text, watermark, logo, deformed people, extra limbs, deformed car, deformed wheels, duplicate, blurry, aerial view, car interior, selfie, portrait, close-up`

- Số ảnh sinh ra: 60 (12 ảnh mỗi nhóm) Số ảnh giữ lại: 25 (5 ảnh mỗi nhóm), loại 35

  | Nhóm                    | Sinh | Giữ | Lý do loại chính                                                               | Box person / car / bus |
  | ----------------------- | ---: | --: | ------------------------------------------------------------------------------ | ---------------------: |
  | G1 trẻ em và xe buýt    |   12 |   5 | Có xe buýt nhưng không có trẻ em rõ                                            |             28 / 5 / 9 |
  | G2 đêm mưa              |   12 |   5 | Không có người băng đường rõ                                                   |            16 / 15 / 8 |
  | G3 ngõ hẹp              |   12 |   5 | Phố rộng thay vì ngõ, ít người đi bộ                                           |            46 / 12 / 0 |
  | G4 sương mù, ngược sáng |   12 |   5 | Xe quá nhỏ trong sương; một ảnh nhìn từ trong khoang lái; một xe buýt sai bánh |            32 / 13 / 6 |
  | G5 giờ tan tầm          |   12 |   5 | Góc nhìn từ trên cao, xe méo, đám đông quá dày                                 |           73 / 39 / 22 |
  | Tổng                    |   60 |  25 |                                                                                |          195 / 84 / 45 |

- Lỗi thường gặp ở ảnh AI:
  - **Không đúng quan hệ không gian trong prompt.** Không ảnh G1 nào có trẻ thật sự ló ra từ sau xe buýt đang đỗ: trẻ đứng hoặc đi giữa đường, xe buýt ở gần (`g1_01`, `g1_02`, `g1_04`). Ảnh gần ý nhất là `g1_05`.
  - **Thiếu vật hoặc vật quá nhỏ.** Hai ảnh sương `g4_01`, `g4_02` không có người, xe buýt chỉ cao khoảng 50 px. Cả bốn ảnh của g2-p1 không có người băng đường rõ nên bị loại hết.
  - **Người và xe biến dạng ở xa.** `g2_05` có người băng đường bị nhòe, không rõ hình (không gán nhãn); `g2_03` hai người dính nhau dưới một ô; đám đông xa ở `g5_02`, `g5_05` tan vào nhau.
  - **Vật vô lý.** `g5_03` có hình người hiện trong kính lái xe buýt; `g5_02` có xe buýt như chồng lên nóc xe buýt khác; `g5_05` có ô tô trên cao lẫn vào dãy nhà.
  - **Bối cảnh không thuần Việt Nam.** Chữ trên biển hiệu, biển số vô nghĩa, nhiều chỗ giống chữ Hán (`g2_01`, `g3_05`); dây điện bị sinh quá dày.
  - **Góc máy và khung hình.** `g5_05` góc hơi cao so với dashcam; `g4_03` có viền đen mỏng trên và dưới.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** mưa và vệt phản chiếu nhìn thấy rõ (G2), trong khi lô CARLA không ảnh nào thấy rõ hạt mưa. Có trẻ em, người cầm ô, áo mưa, nón lá, người đi xe máy, sương mù, ngược sáng và phố đông, đều là thứ lô CARLA thiếu. Mật độ cao hơn hẳn: 195 người và 84 xe con trong 25 ảnh, so với 32 người và 14 box xe con (8 box nên lọc) trong 30 ảnh CARLA. Nhiều mức che khuất hơn: 116/324 box gắn `occluded`.
  - **Kém:** không có nhãn tự động, mask, visibility hay độ sâu; box phải gán và rà nên có sai số chủ quan, nhất là ở đám đông và người tối. Không điều khiển được chính xác vị trí, khoảng cách, góc máy và seed chỉ lặp lại được khi giữ nguyên phiên bản. Hình học, vật lý và chữ có lỗi. Không có chuỗi thời gian.
  - **Kết luận:** dùng ảnh AI để bù đa dạng bối cảnh và thời tiết, dùng CARLA khi cần nhãn chính xác và ca che khuất đo được. Cần kiểm tra trên ảnh thật trước khi kết luận ảnh AI giúp mô hình tốt hơn.

## Cách gán nhãn

- YOLO11x-seg (ultralytics 8.4.215, ảnh đưa vào cỡ 1536, ngưỡng 0,15) gán trước; sau lọc lớp, kích thước và độ tin cậy còn 317 box. Soát từng ảnh: xóa, thêm, đổi lớp và thu box; 188 box giữ nguyên từ YOLO, còn lại là box sửa hoặc thêm. Cuối cùng rà bằng `scripts/label_ai.py`, không đổi thêm box nào. Tổng 324 box.
- `truck` và van tính là `car`; xe máy, xe đạp không gán.
- `person` gồm người đi bộ và người lái xe hai bánh (box theo phần thân người). GUIDE không nói rõ hai trường hợp sau nên tự quy ước: người ngồi sau xe máy, người ngồi trên xe đỗ hoặc ngồi ven đường **có gán** nếu thấy rõ; người trong ô tô, xe buýt **không gán**.
- Người ở xa, dính vào đám đông và không tách được từng người thì không gán. Cờ `occluded` phần lớn suy từ các box chồng nhau, một số box chỉnh riêng sau khi xem ảnh.
