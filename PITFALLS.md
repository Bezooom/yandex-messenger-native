# PITFALLS

Формат: `симптом | корень | как проверить заранее`.

- Стикер уходит JSON-текстом в официальный клиент | `Sticker{FileInfo}` в любом составе сервер молча выбрасывает, единственный рабочий формат – `Image{FileInfo{Id2: "stickers/images/…"}}` | зонд `send_sticker_message` + скриншот официального клиента; не изобретать формат по docs.
- Разбитые картинки стикеров в перечитанной истории | `shortterm_url` строит `/file_shortterm/stickers/…`, а `stickers/`-id – прямой путь CDN (`{host}/{id}?size=large`), отдаёт 404 | перед построением URL проверять префикс id: `stickers/` vs `disk/`.
- Фоновые процессы инструмента получают SIGKILL (137) на загрузке тяжёлых весов | cgroup инструмента ограничен 4 ГБ | запускать тяжёлое через `systemd-run --user --unit=… -p MemoryMax=infinity`.
- Финальная сборка deb не находит `libsoup-3.0`/`webkit2gtk-5.0` при `make dist` | pkg-config пути только в `/tmp/gtk-prefix` | dev-префикс лежит в `.gtk-prefix/root` (gitignored, `/tmp` очищается): `PKG_CONFIG_SYSROOT_DIR=$PWD/.gtk-prefix/root PKG_CONFIG_PATH=$(find .../pkgconfig | paste -sd:)`; у dev-пакетов symlink'и на versioned `.so` — чинить `ln -sfn /usr/lib/x86_64-linux-gnu/<target>`.
- `dpkg-buildpackage` стирает `target/` перед сборкой | `debian/rules: override_dh_auto_clean: cargo clean` | собирать с `-d -nc`, чистить только `debian/yandex-messenger-native` вручную.
- SHA бинаря внутри свежего deb не совпадает с `target/release` | `dh_auto_build` перелинковывает на шаге упаковки, `target/release` — hardlink | сверять `sha256sum` распакованного `/usr/bin/yandex-messenger` с target; при расхождении перепаковать `dpkg-deb -R` → подмена бинаря → `md5sums` → `dpkg-deb --build`.
