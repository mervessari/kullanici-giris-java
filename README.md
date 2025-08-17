# Kullanıcı Giriş Java Projesi

Bu basit Java projesi Maven kullanılarak oluşturulmuştur.

## Proje Yapısı

```
kullanici-giris-java/
├── src/
│   └── main/
│       └── java/
│           └── Main.java
├── pom.xml
└── README.md
```

## Çalıştırma

Projeyi çalıştırmak için aşağıdaki komutları kullanabilirsiniz:

### Maven ile çalıştırma:
```bash
mvn compile
mvn exec:java -Dexec.mainClass="Main"
```

### JAR dosyası oluşturup çalıştırma:
```bash
mvn clean package
java -jar target/kullanici-giris-java-1.0-SNAPSHOT.jar
```

## Gereksinimler

- Java 11 veya üzeri
- Maven 3.6 veya üzeri

## Geliştirme

Bu proje temel bir Java uygulamasıdır. `Main.java` dosyasını düzenleyerek projenizi geliştirebilirsiniz.
