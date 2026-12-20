# C++ Sanal Yikicilar ve Polimorfizm

## Nerede karşılaştım?
Cok dosyalı C++ arac takip projesinde temel sinif isaretcileri uzerinden nesneleri yoneten yapilarda karsilastim.

## Ne öğrendim?
Temel sinifta yikici virtual degilse turetilmis sinifin yikicisi calismayabiliyor; virtual yikici bellek temizliginin sirali yapilmasini sagliyor.

## Örnek
```cpp
struct Temel {
    virtual ~Temel() {}
};

struct Turetilmis : Temel {
    int* p = new int[4];
    ~Turetilmis() override { delete[] p; }
};
```
## Kaynak
[cppreference - Virtual destructor](https://en.cppreference.com/w/cpp/language/destructor)
