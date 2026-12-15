# Derleme

## Gereksinimler

- Qt 6.5 veya üzeri (Widgets, Svg, Concurrent, Network)
- CMake 3.21+
- Ninja
- C++17 derleyicisi: MSVC veya MinGW

## Derleme

```bash
cmake -S . -B build -G Ninja -DCMAKE_PREFIX_PATH=/path/to/Qt/6.x/<kit>
cmake --build build
```

Qt yolu örneği: `C:/Qt/6.8.3/msvc2022_64`. MinGW kullanıyorsanız Qt'nin MinGW kitini ve eşleşen derleyici klasörünün `bin` dizinini `PATH` içine ekleyin.

## Dağıtım klasörü

Derlenen `ParsOfisAraclari.exe` için Qt çalışma zamanı DLL'lerini `windeployqt` ile yanına kopyalayın:

```bash
windeployqt --release "<dağıtım klasörü>\ParsOfisAraclari.exe"
```

## Kurulum paketi (Setup)

[Inno Setup 6](https://jrsoftware.org/isinfo.php) kurulu olmalıdır.

```bash
iscc /DPayloadDir="<dağıtım klasörü>" /DOutputDir="<çıktı klasörü>" packaging/installer.iss
```

Çıktı adı `Pars-Ofis-Araclari-Setup-<sürüm>.exe` biçimindedir.

## Portable paket

Dağıtım klasörünün tamamını bir zip dosyasına koyun. Dosya adı `Pars-Ofis-Araclari-Portable-<sürüm>.zip` olmalıdır.

## Sürüm numarası

Sürüm üç yerde tutulur ve birlikte güncellenmelidir:

- `CMakeLists.txt` içindeki `project(... VERSION ...)`
- `src/main.cpp` içindeki `setApplicationVersion(...)`
- `packaging/installer.iss` içindeki `AppVersion`

Exe'nin Windows sürüm bilgisi (`resources/app.rc.in` üzerinden) CMake proje sürümünden otomatik gelir; ayrıca güncellenmesi gerekmez. README'deki paket adları da (`...-<sürüm>.exe`) elle güncellenir.
