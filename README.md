Linux DNS Değiştirici, Linux sistemlerde DNS adreslerini kolayca değiştirebilmek için geliştirilmiş basit ve kullanışlı bir araçtır. Program, /etc/resolv.conf dosyasını düzenleyerek kullanıcıların DNS ayarlarını hızlı bir şekilde değiştirmesine olanak sağlar. Bu proje geliştirilirken Ahmet Emin Dilben'in çalışmalarından ilham alınmıştır. Ancak araç sıfırdan yeniden yazılmış olup bağımsız bir geliştirme çalışmasıdır.

Kurulumu ve kullanımı oldukça kolaydır ve Linux dağıtımlarının büyük çoğunluğunda çalışacak şekilde tasarlanmıştır.

# Derleme (Executable Oluşturma)

Programı kaynak koddan çalıştırmak veya tek dosyalık çalıştırılabilir bir dosya oluşturmak için aşağıdaki adımları takip edebilirsiniz.

## Gereksinimler

Sisteminizde Python 3 ve PyInstaller kurulu olmalıdır.

### Python Kurulumu

Arch Linux / CachyOS:

```bash
sudo pacman -S python python-pip
```

Ubuntu / Debian:

```bash
sudo apt install python3 python3-pip
```

### PyInstaller Kurulumu

```bash
pip install pyinstaller
```

Kurulumun başarılı olduğunu doğrulamak için:

```bash
pyinstaller --version
```

## Projeyi Derleme

Terminali proje klasöründe açın ve aşağıdaki komutu çalıştırın:

```bash
python -m PyInstaller --windowed --onefile --name "DNS Degistirici" DNSdegistir_gui.py
```

Derleme işlemi tamamlandıktan sonra oluşturulan çalıştırılabilir dosya `dist` klasörü içerisinde bulunacaktır.

```text
Proje/
├── DNSdegistir_gui.py
├── build/
├── dist/
│   └── DNS Degistirici
└── DNS Degistirici.spec
```

## Kaynak Koddan Çalıştırma

Projeyi doğrudan Python ile çalıştırmak için:

```bash
python DNSdegistir_gui.py
```

veya

```bash
python3 DNSdegistir_gui.py
```

## Not

DNS ayarlarını değiştirebilmek için programın yönetici (root) yetkileriyle çalıştırılması gerekebilir. Bazı Linux dağıtımlarında DNS yapılandırması NetworkManager veya systemd-resolved tarafından yönetildiğinden, değişikliklerin uygulanabilmesi için ilgili servislerin yeniden başlatılması gerekebilir.
