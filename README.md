# Betty: готовые прошивки

Отсюда голосовой ассистент Betty (плата Guition JC3248W535) сам скачивает обновления по Wi-Fi. Ключей, паролей и личных данных в файлах нет: они хранятся только на плате.

- `version.json`: номер последней прошивки, её размер, контрольная сумма и что нового.
- `betty-N.bin`: сама прошивка.

Прошивка только для личного некоммерческого использования: модель фразы «Ok Betty» обучена в том числе на [ESC-50](https://github.com/karolpiczak/ESC-50) (CC BY-NC 3.0). Другие данные и программы внутри: [ESP-IDF](https://github.com/espressif/esp-idf) (Apache 2.0), [LVGL](https://github.com/lvgl/lvgl) (MIT), [stb_image](https://github.com/nothings/stb) (общественное достояние), LibriTTS-R, FLEURS и Speech Commands (CC BY 4.0).
