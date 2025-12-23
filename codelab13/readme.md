# Codelab 13: Persistensi Data

## Informasi Mahasiswa

- **Nama**: Ahmad Fadlih Wahyu Sardana
- **NIM**: 2341720069
- **Kelas**: TI-3F / 03

---

## Daftar Isi

1. [Praktikum 1: Konversi Dart Model ke JSON](#praktikum-1-konversi-dart-model-ke-json)
2. [Praktikum 2: Menangani Error Parsing JSON](#praktikum-2-menangani-error-parsing-json)
3. [Praktikum 3: Menggunakan Konstanta untuk Key JSON](#praktikum-3-menggunakan-konstanta-untuk-key-json)
4. [Praktikum 4: SharedPreferences](#praktikum-4-sharedpreferences)
5. [Praktikum 5: Akses Filesystem dengan Path Provider](#praktikum-5-akses-filesystem-dengan-path-provider)
6. [Praktikum 6: Membaca dan Menulis File](#praktikum-6-membaca-dan-menulis-file)
7. [Praktikum 7: Secure Storage](#praktikum-7-secure-storage)

---

## Praktikum 1: Konversi Dart Model ke JSON

### Tujuan Pembelajaran
Pada praktikum ini, kita akan mempelajari cara:
- Membaca file JSON dari assets
- Mengonversi data JSON String menjadi objek Dart
- Membuat model class dengan constructor fromJson
- Melakukan serialization (objek Dart ke JSON)
- Menampilkan data dalam bentuk ListView

### Penjelasan Konsep

**JSON (JavaScript Object Notation)** adalah format pertukaran data yang ringan dan mudah dibaca. Dalam Flutter, kita sering perlu mengonversi data JSON menjadi objek Dart agar lebih mudah dimanipulasi, dan sebaliknya.

**Deserialization**: Proses mengubah JSON String menjadi objek Dart  
**Serialization**: Proses mengubah objek Dart menjadi JSON String

### Langkah 1: Buat Project Baru

Buatlah sebuah project flutter baru dengan nama store_data_nama (beri nama panggilan Anda) di folder week-13/src/ repository GitHub Anda.

### Langkah 2: Buka file main.dart

Ketiklah kode seperti berikut ini.

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter JSON Demo - aziz',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
      ),
      home: const MyHomePage(),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key});

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Flutter JSON Demo - aziz'),
      ),
      body: Container(),
    );
  }
}
```

### Soal 1

1. Tambahkan nama panggilan Anda pada title app sebagai identitas hasil pekerjaan Anda.

```dart
@override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter JSON Demo - aziz',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
      ),
      home: const MyHomePage(),
    );
  }
```

2. Gantilah warna tema aplikasi sesuai kesukaan Anda.

```dart
class MyHomePage extends StatelessWidget {
  const MyHomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Flutter JSON Demo - aziz'),
      ),
      body: Center(
        child: Padding(
          padding: const EdgeInsets.all(16.0),
          child: Text(
            'Soal 1 - Merubah Warna Tema Aplikasi',
            textAlign: TextAlign.center,
            style: TextStyle(
              fontSize: 24,
              color: Colors.pink.shade900,
              fontWeight: FontWeight.bold,
            ),
          ),
        ),
      ),
    );
  }
}
```

3. Lakukan commit hasil jawaban Soal 1 dengan pesan "W13: Jawaban Soal 1"

### Langkah 3: Buat folder baru assets

Buat folder baru assets di root project Anda

### Langkah 4: Buat file baru pizzalist.json

Letakkan file ini di dalam folder assets, lalu salin data JSON berikut ke file tersebut.

```json
[
  {
    "id": 1,
    "pizzaName": "Margherita",
    "description": "Pizza with tomato, fresh mozzarella and basil",
    "price": 8.75,
    "imageUrl": "images/margherita.png"
  },
  {
    "id": 2,
    "pizzaName": "Marinara",
    "description": "Pizza with tomato, garlic and oregano",
    "price": 7.5,
    "imageUrl": "images/marinara.png"
  },
  {
    "id": 3,
    "pizzaName": "Napoli",
    "description": "Pizza with tomato, garlic and anchovies",
    "price": 9.5,
    "imageUrl": "images/marinara.png"
  },
  {
    "id": 4,
    "pizzaName": "Carciofi",
    "description": "Pizza with tomato, fresh mozzarella and artichokes",
    "price": 8.8,
    "imageUrl": "images/marinara.png"
  },
  {
    "id": 5,
    "pizzaName": "Bufala",
    "description": "Pizza with tomato, buffalo mozzarella and basil",
    "price": 12.5,
    "imageUrl": "images/marinara.png"
  }
]
```

### Langkah 5: Edit pubspec.yaml

Tambahkan referensi folder assets ke file pubspec.yaml seperti berikut ini.

```yaml
uses-material-design: true
assets:
  - assets/pizzalist.json
```

### Langkah 6: Edit maint.dart

Buatlah variabel seperti berikut ini class \_MyHomePageState.

```dart
  String pizzaString = '';
```

### Langkah 7: Tetap di main.dart

Untuk membaca isi dari file pizzalist.json di dalam class \_MyHomePageState, tambahkan method readJsonFile seperti kode berikut untuk membaca file json.

```dart
  Future readJsonFile() async {
    String myString = await DefaultAssetBundle.of(context)
        .loadString('assets/pizzalist.json');

    setState(() {
      pizzaString = myString;
    });
  }
```

### Langkah 8: Panggil method readJsonFile

Panggil method readJsonFile di initState

```dart
  @override
  void initState() {
    super.initState();
    readJsonFile();
  }
```

### Langkah 9: Tampilkan hasil JSON

Kemudian tampilkan hasil JSON di body scaffold.

```dart
body:Text(pizzaString),
```

### Langkah 10: Run

Jika kode sudah benar, aplikasi akan menampilkan raw JSON string yang berisi list pizza dalam format JSON.

**Penjelasan hasil:**
- Data JSON dari file assets berhasil dibaca
- String JSON ditampilkan dalam bentuk raw text di layar
- Ini adalah langkah pertama sebelum parsing JSON ke objek Dart

### Soal 2

**Jawaban:**

Aplikasi berhasil menampilkan konten file `pizzalist.json` sebagai raw string. Hasilnya menunjukkan array JSON dengan 5 objek pizza, masing-masing berisi properti:
- `id`: nomor identifikasi pizza
- `pizzaName`: nama pizza
- `description`: deskripsi pizza
- `price`: harga pizza
- `imageUrl`: URL gambar pizza

Data ini akan kita parsing menjadi objek Dart pada langkah selanjutnya agar lebih mudah dimanipulasi.

### Langkah 11: Buat file baru pizza.dart

Kita ingin mengubah data json tersebut dari String menjadi objek List. Maka perlu membuat file class baru di folder lib/model dengan nama file pizza.dart.

### Langkah 12: Model pizza.dart

Ketik kode berikut pada file pizza.dart

```dart
class Pizza {
  final int id;
  final String pizzaName;
  final String description;
  final double price;
  final String imageUrl;
}
```

### Langkah 13: Buat constructor()

Di dalam class Pizza definisikan constructor fromJson, yang mana akan mengambil data berupa Map sebagai parameter dan mengubah Map ke objek Pizza seperti kode berikut:

```dart
  factory Pizza.fromJson(Map<String, dynamic> json) {
    return Pizza(
      id: json['id'] ?? 0,
      pizzaName: json['pizzaName'] ?? '',
      description: json['description'] ?? '',
      price: (json['price'] as num?)?.toDouble() ?? 0.0,
      imageUrl: json['imageUrl'] ?? '',
    );
  }
```

### Langkah 14: Pindah ke class \_MyHomePageState

Tambahkan kode jsonDecode seperti berikut.

```dart
  Future<List<Pizza>> readJsonFile() async {
    String myString = await DefaultAssetBundle.of(context)
        .loadString('assets/pizzalist.json');
    List pizzaMapList = jsonDecode(myString);
```

### Langkah 15: Pastikan impor class

Perhatikan pada bagian atas file bahwa telah berhasil impor kedua file berikut.

```dart
import 'dart:convert';
import 'package:store_data_fadlih/model/pizza.dart';
```

Anda telah berhasil mengimpor pustaka yang diperlukan dan melakukan decoding string JSON menjadi List pizzaMapList pada Langkah ini. Selanjutnya, kita akan mengonversi List Map tersebut menjadi List objek Dart (List<Pizza>).

### Langkah 16: Konversi List Map ke List Objek Dart

Di dalam method readJsonFile(), setelah baris List pizzaMapList = jsonDecode(myString);, tambahkan kode berikut untuk mengonversi setiap Map di pizzaMapList menjadi objek Pizza dan menyimpannya ke myPizzas.

```dart
    List<Pizza> myPizzas = [];
    for (var pizza in pizzaMapList) {
      Pizza myPizza = Pizza.fromJson(pizza);
      myPizzas.add(myPizza);
    }
```

### Langkah 17: return myPizzas

Hapus atau komentari setState yang menampilkan pizzaString dari Langkah 7. Kemudian, kembalikan myPizzas.

```dart
    return myPizzas;
```

### Langkah 18: Perbarui Signature Method

Perbarui signature method readJsonFile() untuk secara eksplisit menunjukkan bahwa ia mengembalikan Future yang berisi List.

```dart
 Future<List<Pizza>> readJsonFile() async {
```

### Langkah 19: Deklarasikan Variabel State

Di dalam class \_MyHomePageState, deklarasikan variabel state baru untuk menampung List objek Pizza.

```dart
    List<Pizza> myPizzas = [];
```

### Langkah 20: Panggil di initState dan Perbarui State

Perbarui method initState() di \_MyHomePageState untuk memanggil readJsonFile(). Karena readJsonFile() mengembalikan Future, gunakan .then() untuk mendapatkan hasilnya, dan perbarui state myPizzas.

```dart
  @override
  void initState() {
    super.initState();
    readJsonFile().then((value) {
      setState(() {
        myPizzas = value;
      });
    });
  }
```

### Langkah 21: Tampilkan Data di ListView

Perbarui body dari Scaffold untuk menggunakan ListView.builder yang menampilkan pizzaName sebagai judul dan description sebagai subjudul dari setiap objek Pizza.

```dart
body: ListView.builder(
  itemCount: myPizzas.length,
  itemBuilder: (context, index) {
    return ListTile(
      title: Text(myPizzas[index].pizzaName),
      subtitle: Text(myPizzas[index].description),
    );
  },
 ));
}
```

### Langkah 22: Run

Jalankan aplikasi. Sekarang, Anda akan melihat data pizza ditampilkan dalam daftar yang lebih terstruktur sebagai objek List Dart.

**Penjelasan hasil:**
- Data JSON berhasil di-parse menjadi List<Pizza>
- Setiap item ditampilkan dalam ListTile
- Title menampilkan nama pizza
- Subtitle menampilkan deskripsi pizza
- Data lebih mudah diakses dan dimanipulasi sebagai objek

### Soal 3

**Jawaban:**

Aplikasi berhasil menampilkan data pizza dalam bentuk ListView dengan struktur yang rapi:

1. **Margherita** - Pizza with tomato, fresh mozzarella and basil - $8.75
2. **Marinara** - Pizza with tomato, garlic and oregano - $7.50
3. **Napoli** - Pizza with tomato, garlic and anchovies - $9.50
4. **Carciofi** - Pizza with tomato, fresh mozzarella and artichokes - $8.80
5. **Bufala** - Pizza with tomato, buffalo mozzarella and basil - $12.50

**Keuntungan menggunakan objek Dart:**
- Type-safe: Compiler bisa detect error saat development
- Autocomplete: IDE bisa suggest property yang tersedia
- Easy manipulation: Bisa sort, filter, map dengan mudah
- Maintainable: Perubahan struktur data lebih mudah dikelola

### Langkah 23: Tambahkan Method toJson() (Serialization)

Di file pizza.dart, tambahkan method toJson() ke class Pizza. Method ini berfungsi untuk mengonversi objek Dart kembali menjadi Map (langkah pertama menuju JSON String).

```dart
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'pizzaName': pizzaName,
      'description': description,
      'price': price,
      'imageUrl': imageUrl,
    };
  }
```

### Langkah 24: Buat Fungsi Konversi JSON String

Di main.dart, tambahkan fungsi convertToJSON di dalam \_MyHomePageState untuk menggunakan jsonEncode (dari dart:convert) yang mengubah List objek Dart menjadi JSON String.

```dart
  String convertToJSON(List<Pizza> pizzas) {
    return jsonEncode(pizzas.map((pizza) => pizza.toJson()).toList());
  }
```

### Langkah 25: Tampilkan Output JSON di Konsol

Di method readJsonFile(), tambahkan kode untuk memanggil convertToJSON dan mencetak hasilnya ke Debug Console sebelum mengembalikan myPizzas.

```dart
String json = convertToJSON(myPizzas);
print(json);
return myPizzas;
```

### Langkah 26: Cek Output Konsol

Jalankan aplikasi. Periksa Debug Console untuk melihat List objek Pizza telah berhasil dikonversi kembali menjadi JSON String.

**Output yang diharapkan di Debug Console:**
```json
[{"id":1,"pizzaName":"Margherita","description":"Pizza with tomato, fresh mozzarella and basil","price":8.75,"imageUrl":"images/margherita.png"},{"id":2,"pizzaName":"Marinara",...}]
```

**Penjelasan:**
- Method `toJson()` berhasil mengonversi objek Pizza ke Map
- `jsonEncode()` mengonversi List<Map> menjadi JSON String
- Ini berguna saat kita perlu mengirim data ke API atau menyimpan ke storage
- Proses serialization dan deserialization sudah complete

---

## Praktikum 2: Menangani Error Parsing JSON

### Tujuan Pembelajaran
Pada praktikum ini, kita akan mempelajari cara:
- Menangani error parsing JSON dengan data yang tidak konsisten
- Menggunakan tryParse untuk konversi tipe data
- Menerapkan null coalescing operator (??)
- Memberikan default value untuk data yang hilang
- Membuat aplikasi yang robust terhadap data yang tidak valid

### Penjelasan Konsep

Dalam aplikasi real-world, data dari API atau file eksternal tidak selalu konsisten. Kita perlu handle berbagai kemungkinan:
- Tipe data yang tidak sesuai (string instead of int)
- Field yang hilang (null values)
- Format yang tidak valid

**Error Handling Strategy:**
- `tryParse`: Safe parsing yang return null jika gagal
- Null coalescing (`??`): Provide default value
- Ternary operator: Conditional value assignment
- Try-catch: Handle runtime errors

### Langkah 1: Simulasikan Error

Anggaplah Anda telah mengganti file pizzalist.json dengan data yang tidak konsisten.

### Langkah 2: Lihat Error Tipe Data String ke Int

Jika ID pizza di JSON dikirim sebagai String (misalnya "id": "1" di JSON) sementara model Dart mengharapkan int, Anda akan melihat runtime error.

### Langkah 3: Terapkan tryParse dan Null Coalescing pada ID

Di Pizza.fromJson (file pizza.dart), ganti cara mendapatkan nilai id menggunakan int.tryParse dan null coalescing operator (??) untuk memberikan nilai default 0 jika parsing gagal atau nilainya null. Tujuannya adalah memastikan nilai id selalu integer.

### Langkah 4: Simulasikan Error Null pada String

Jika Anda menjalankan ulang dan ada bidang yang hilang (misalnya imageUrl hilang), Anda mungkin mendapatkan error Null.

### Langkah 5: Terapkan Null Coalescing pada String

Tambahkan null coalescing operator (??) pada imageUrl untuk memberikan string kosong ('') jika nilai yang diterima adalah null. Lakukan hal yang sama untuk bidang String lainnya seperti pizzaName dan description jika perlu.

### Langkah 6: Gunakan toString() untuk Field String

Untuk memastikan semua nilai yang digunakan sebagai String benar-benar String (bahkan jika mereka mungkin dikirim sebagai int atau tipe lain), gunakan toString().

### Langkah 7: Simulasikan Error Tipe Data String ke Double

Jika Anda menjalankan ulang, Anda mungkin menemukan error saat mengonversi String ke Double untuk bidang price.

### Langkah 8: Terapkan double.tryParse

Terapkan double.tryParse dengan null coalescing (?? 0) untuk bidang price, sama seperti yang Anda lakukan pada id.

### Langkah 9: Run dan Perhatikan Output Null

Setelah mengimplementasikan semua perbaikan tipe data, aplikasi akan berjalan, tetapi mungkin menampilkan "null" di UI jika ada bidang yang hilang atau gagal diparsing (seperti pizzaName atau description).

**Masalah yang muncul:**
- ListTile menampilkan text "null" untuk field yang kosong
- Tampilan tidak user-friendly
- Perlu handling khusus untuk null values di UI layer

### Langkah 10: Tambahkan Operator Ternary untuk Output User-Friendly

Perbaiki masalah tampilan "null" dengan menambahkan operator ternary yang memeriksa apakah nilai null sebelum mengubahnya menjadi String. Jika null, berikan nilai pengganti yang ramah pengguna seperti 'No name' atau string kosong ('').

```dart
factory Pizza.fromJson(Map<String, dynamic> json) {
  return Pizza(
    id: int.tryParse(json['id'].toString()) ?? 0,
    pizzaName: json['pizzaName'] != null ? json['pizzaName'].toString() : 'No name',
    description: json['description'] != null ? json['description'].toString() : 'No description',
    price: double.tryParse(json['price'].toString()) ?? 0.0,
    imageUrl: json['imageUrl'] != null ? json['imageUrl'].toString() : '',
  );
}
```

**Penjelasan:**
- Operator ternary (`condition ? true : false`) check null sebelum convert
- Provide default value yang meaningful untuk user
- 'No name' lebih informatif daripada empty atau 'null'
- Empty string untuk imageUrl karena tidak ditampilkan di UI

### Langkah 11: Run

Jalankan aplikasi. Sekarang data yang tidak konsisten telah ditangani dengan baik, dan UI tidak menampilkan nilai null.

**Hasil setelah implementasi:**
- Aplikasi tidak crash meskipun data tidak konsisten
- Field yang null diganti dengan default value yang friendly
- User experience lebih baik
- Aplikasi robust terhadap bad data

### Soal 4

**Jawaban:**

Setelah implementasi error handling yang proper, aplikasi dapat menangani berbagai kondisi data:

**1. Handling Tipe Data Tidak Sesuai:**
```dart
// JSON dengan id sebagai string
{"id": "1", "pizzaName": "Margherita", ...}

// Berhasil di-parse dengan int.tryParse
id: int.tryParse(json['id'].toString()) ?? 0
```

**2. Handling Null Values:**
```dart
// JSON dengan field yang hilang
{"id": 1, "price": 8.5}
// pizzaName dan description null

// Ditampilkan sebagai:
Title: "No name"
Subtitle: "No description"
```

**3. Handling Invalid Price:**
```dart
// JSON dengan price sebagai string
{"id": 1, "pizzaName": "Test", "price": "invalid"}

// Berhasil dengan default value:
price: 0.0
```

**Key Learnings:**
- Always validate and sanitize external data
- Use tryParse for safe type conversion
- Provide meaningful default values
- Never assume data is always valid
- Handle null gracefully in UI

---

## Praktikum 3: Menggunakan Konstanta untuk Key JSON

### Tujuan Pembelajaran
Pada praktikum ini, kita akan mempelajari cara:
- Menggunakan konstanta untuk JSON keys
- Meningkatkan code safety dengan menghindari magic strings
- Membuat kode yang lebih maintainable
- Mengurangi risiko typo pada key names

### Penjelasan Konsep

**Magic Strings** adalah string literal yang digunakan langsung dalam kode. Ini berbahaya karena:
- Typo tidak terdeteksi saat compile time
- Sulit untuk find and replace
- Tidak ada autocomplete dari IDE
- Rentan terhadap inconsistency

**Solution: Constants**
```dart
// Bad - Magic String
final name = json['pizzaName'];

// Good - Constant
const String keyPizzaName = 'pizzaName';
final name = json[keyPizzaName];
```

### Langkah 1: Buka pizza.dart dan Buat Konstanta

Di bagian atas file pizza.dart, di luar class Pizza, deklarasikan konstanta untuk setiap kunci JSON.

```dart
// JSON Keys Constants
const String keyId = 'id';
const String keyPizzaName = 'pizzaName';
const String keyDescription = 'description';
const String keyPrice = 'price';
const String keyImageUrl = 'imageUrl';

class Pizza {
  // ... class implementation
}
```

**Keuntungan:**
- Single source of truth untuk key names
- Compile-time error jika typo pada constant name
- IDE autocomplete untuk constant names
- Easy refactoring jika key names berubah

### Langkah 2: Perbarui fromJson() menggunakan Konstanta

Di constructor Pizza.fromJson, ganti semua string literal kunci JSON dengan konstanta.

```dart
factory Pizza.fromJson(Map<String, dynamic> json) {
  return Pizza(
    id: int.tryParse(json[keyId].toString()) ?? 0,
    pizzaName: json[keyPizzaName] != null ? json[keyPizzaName].toString() : 'No name',
    description: json[keyDescription] != null ? json[keyDescription].toString() : 'No description',
    price: double.tryParse(json[keyPrice].toString()) ?? 0.0,
    imageUrl: json[keyImageUrl] != null ? json[keyImageUrl].toString() : '',
  );
}
```

**Perbandingan:**
```dart
// Before - Magic String
id: json['id']  // Typo not detected: json['idd']

// After - Constant
id: json[keyId]  // Typo detected: json[keyIdd] compile error
```

### Langkah 3: Perbarui toJson() menggunakan Konstanta

Perbarui method toJson() dengan konstanta yang sama.

```dart
Map<String, dynamic> toJson() {
  return {
    keyId: id,
    keyPizzaName: pizzaName,
    keyDescription: description,
    keyPrice: price,
    keyImageUrl: imageUrl,
  };
}
```

**Konsistensi terjamin:**
- fromJson dan toJson menggunakan key yang sama
- Perubahan key cukup di satu tempat (konstanta)
- Tidak ada risiko mismatch antara serialization dan deserialization

### Langkah 4: Run

Jalankan aplikasi. Tidak akan ada perubahan visual, tetapi kode Anda kini lebih safe dan maintainable.

### Soal 5

**Jawaban:**

**Jelaskan maksud kode lebih safe dan maintainable!**

### 1. Lebih Safe (Aman)

**a. Compile-Time Error Detection**
```dart
// Magic String - Typo tidak terdeteksi
final name = json['pizaName'];  // Runtime error

// Constant - Typo terdeteksi saat compile
final name = json[keyPizaName];  // Compile error
```

**b. Type Safety**
```dart
// String bisa salah ketik tanpa warning
json['pizzaName']
json['pizzName']  // Different string, no error

// Constant adalah identifier, typo langsung terdeteksi
json[keyPizzaName]
json[keyPizzName]  // Undefined variable error
```

**c. Refactoring Safety**
- IDE bisa track usage dari konstanta
- Find all references mudah dilakukan
- Rename refactoring aman dan otomatis

### 2. Lebih Maintainable (Mudah Maintenance)

**a. Single Source of Truth**
```dart
// API berubah: 'pizzaName' → 'name'

// Tanpa konstanta: Update di banyak tempat
fromJson: json['pizzaName']  // Update manual
toJson: {'pizzaName': name}   // Update manual  
validation: if (json['pizzaName'])  // Update manual

// Dengan konstanta: Update di satu tempat
const keyPizzaName = 'name';  // Cukup update ini
// Semua usage otomatis update!
```

**b. Code Readability**
```dart
// Magic string - Unclear intent
final data = json['pn'];

// Constant - Self-documenting
const keyPizzaName = 'pn';
final data = json[keyPizzaName];  // Jelas ini pizza name
```

**c. Consistency Guaranteed**
```dart
// Tanpa konstanta - Rentan inconsistency
fromJson: json['pizzaName']
toJson: {'pizza_name': name}  // Key berbeda!

// Dengan konstanta - Selalu konsisten
const keyPizzaName = 'pizzaName';
fromJson: json[keyPizzaName]   // Same key
toJson: {keyPizzaName: name}   // Same key
```

### 3. Real-World Benefits

**Scenario: API Migration**
```dart
// Old API uses snake_case
const keyPizzaName = 'pizza_name';

// New API uses camelCase
const keyPizzaName = 'pizzaName';

// Cukup ganti 1 line, semua code terupdate!
```

**Scenario: Multiple Models**
```dart
// Shared keys across models
const keyId = 'id';
const keyName = 'name';

class Pizza {
  fromJson(json) => Pizza(id: json[keyId], name: json[keyName]);
}

class User {
  fromJson(json) => User(id: json[keyId], name: json[keyName]);
}
// Consistent naming!
```

### Kesimpulan

Menggunakan konstanta untuk JSON keys adalah **best practice** karena:
- Mencegah runtime errors dari typo
- Mudah maintenance saat API berubah
- Code lebih readable dan self-documenting
- IDE support (autocomplete, refactoring)
- Konsistensi terjamin
- Scalable untuk project besar

Investasi kecil (declare constants) memberikan benefit besar dalam jangka panjang!

---

## Praktikum 4: SharedPreferences

### Tujuan Pembelajaran
Pada praktikum ini, kita akan mempelajari cara:
- Menggunakan SharedPreferences untuk penyimpanan data sederhana
- Menyimpan dan membaca data persistent
- Menghapus data dari storage
- Implementasi counter yang persist across app restarts

### Penjelasan Konsep

**SharedPreferences** adalah key-value storage yang digunakan untuk menyimpan data sederhana secara persistent. Data tidak hilang meskipun aplikasi ditutup.

**Use Cases:**
- User preferences (theme, language)
- App settings
- Simple counters
- Cache data
- Login status

**Limitations:**
- Hanya untuk data sederhana
- Tidak aman untuk sensitive data
- Tidak untuk data dalam jumlah besar
- Synchronous read bisa slow untuk large data

### Langkah 1: Tambahkan Dependensi

Di Terminal, tambahkan package shared_preferences.

```pub
flutter pub add shared_preferences
```

### Langkah 2: Install Dependensi

Jalankan flutter pub get jika editor Anda tidak melakukannya secara otomatis.

### Langkah 3: Lakukan Import

Di file main.dart, tambahkan import untuk shared_preferences.

```dart
import 'package:shared_preferences/shared_preferences.dart';
```

### Langkah 4: Tambahkan Variabel appCounter

Di dalam class \_MyHomePageState (atau State class yang Anda gunakan), deklarasikan variabel appCounter.

```dart
  int appCounter = 0;
```

### Langkah 5: Buat Method readAndWritePreference

Buat method asinkron readAndWritePreference().

```dart
  Future<void> readAndWritePreference() async {}
```

### Langkah 6: Dapatkan Instance SharedPreferences

Di dalam method tersebut, dapatkan instance SharedPreferences. Perlu diingat bahwa ini adalah operasi asinkron, jadi gunakan await.

```dart
    SharedPreferences prefs = await SharedPreferences.getInstance();
```

### Langkah 7: Baca, Cek Null, dan Increment Counter

Baca nilai appCounter dari storage. Gunakan null coalescing (?? 0) untuk memastikan nilai default 0 jika data belum ada. Kemudian increment nilai tersebut.

```dart
    appCounter = prefs.getInt('appCounter') ?? 0;
    appCounter++;
```

### Langkah 8: Simpan Nilai Baru

Simpan nilai appCounter yang sudah di-increment kembali ke storage menggunakan prefs.setInt().

```dart
    await prefs.setInt('appCounter', appCounter);
```

### Langkah 9: Perbarui State

Panggil setState() untuk memperbarui UI dengan nilai baru appCounter.

```dart
    setState(() {
      appCounter = appCounter;
    });
  }
```

### Langkah 10: Panggil di initState()

Panggil readAndWritePreference() di initState() agar penghitung dibaca saat aplikasi pertama kali dibuka.

```dart
  void initState() {
    super.initState();
    readAndWritePreference();
  }
```

### Langkah 11: Perbarui Tampilan (body)

Ganti body Scaffold Anda dengan tata letak yang menampilkan hitungan dan tombol 'Reset counter'.

```dart
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.spaceEvenly,
          children: [
            Text(
              'You have opened the app $appCounter times.',
              style: const TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
            ElevatedButton(
              onPressed: () {
                deletePreference();
              },
              child: const Text('Reset Counter'),
            ),
          ],
```

### Langkah 12: Run

Aplikasi sekarang akan menampilkan "You have opened the app 1 times" (jika ini pembukaan pertama).

**Hasil yang diharapkan:**
- Counter increment setiap kali app dibuka
- Data persist meskipun app ditutup dan dibuka lagi
- Text menampilkan jumlah berapa kali app telah dibuka

### Langkah 13: Buat Method deletePreference()

Tambahkan method asinkron deletePreference() yang berfungsi untuk menghapus data menggunakan prefs.clear().

```dart
  Future<void> deletePreference() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    await prefs.clear();
    setState(() {
      appCounter = 0;
    });
  }
```

### Langkah 14: Panggil deletePreference()

Hubungkan deletePreference() ke tombol 'Reset counter'.

```dart
              onPressed: () {
                deletePreference();
              },
              child: const Text('Reset Counter'),
```

### Langkah 15: Run

Jalankan aplikasi. Tombol reset sekarang akan berfungsi, menghapus semua pasangan kunci-nilai dan mereset hitungan.

### Soal 6

**Jawaban:**

Aplikasi berhasil mengimplementasikan persistent counter menggunakan SharedPreferences:

**Fitur yang Diimplementasikan:**

1. **Auto Increment Counter**
   - Counter otomatis increment saat app dibuka
   - Data disimpan di SharedPreferences
   - Persist across app restarts

2. **Reset Functionality**
   - Tombol "Reset Counter" menghapus data
   - Counter kembali ke 0
   - prefs.clear() menghapus semua data

**Testing Scenario:**

```
Test 1 - First Open:
- App dibuka pertama kali
- Display: "You have opened the app 1 times"
- Data tersimpan: appCounter = 1

Test 2 - Second Open:
- App ditutup kemudian dibuka lagi
- Display: "You have opened the app 2 times"
- Data tersimpan: appCounter = 2

Test 3 - Reset:
- Tap tombol "Reset Counter"
- Display: "You have opened the app 0 times"
- Data dihapus dari SharedPreferences

Test 4 - After Reset:
- App ditutup kemudian dibuka lagi
- Display: "You have opened the app 1 times"
- Counter mulai dari awal lagi
```

**Key Learnings:**
- SharedPreferences cocok untuk simple persistent data
- Data survive app restart
- Easy to implement (getInstance, getInt, setInt, clear)
- Synchronous API (modern app should use async)
- Good for preferences, not for large data

---

## Praktikum 5: Akses Filesystem dengan Path Provider

### Tujuan Pembelajaran
Pada praktikum ini, kita akan mempelajari cara:
- Menggunakan path_provider untuk akses file system
- Mendapatkan path direktori dokumen dan temporary
- Memahami perbedaan berbagai direktori dalam aplikasi
- Persiapan untuk operasi file I/O

### Penjelasan Konsep

**Path Provider** adalah plugin Flutter yang menyediakan akses ke lokasi filesystem yang umum digunakan pada platform mobile.

**Directory Types:**

1. **Documents Directory (`getApplicationDocumentsDirectory`)**
   - Data yang dibuat oleh user
   - Persist across app updates
   - Included in device backups
   - Visible to user (pada beberapa platform)
   - Example: User files, databases

2. **Temporary Directory (`getTemporaryDirectory`)**
   - Data cache temporary
   - Dapat dihapus sistem kapan saja
   - Tidak included in backups
   - Example: Downloaded files, image cache

3. **Application Support Directory** (tidak digunakan di praktikum ini)
   - App-specific files
   - Persist across updates
   - Hidden from user

### Langkah 1: Tambahkan Dependensi

Tambahkan package path_provider melalui Terminal.

```dart
flutter pub add path_provider
```

### Langkah 2: Lakukan Import

Di file main.dart, tambahkan import untuk path_provider.

```dart
import 'package:path_provider/path_provider.dart';
```

### Langkah 3: Tambahkan Variabel Path State

Di State class Anda, tambahkan variabel untuk menyimpan jalur direktori dokumen dan temporer.

```dart
  String documentPath = '';
  String tempPath = '';
```

### Langkah 4: Buat Method getPaths()

Buat method asinkron getPaths() yang menggunakan getApplicationDocumentsDirectory() dan getTemporaryDirectory() untuk mengambil jalur sistem file yang tepat, lalu perbarui state.

```dart
  Future getPaths() async {
    final docDir = await getApplicationDocumentsDirectory();
    final tempDir = await getTemporaryDirectory();
    setState(() {
      documentPath = docDir.path;
      tempPath = tempDir.path;
    });
  }
```

### Langkah 5: Panggil getPaths() di initState()

Panggil getPaths() di initState().

```dart
@override
void initState() {
  super.initState();
  getPaths();
}
```

### Langkah 6: Perbarui Tampilan

Perbarui body Scaffold untuk menampilkan kedua jalur yang telah diambil.

```dart
Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Path Provider - Ahmad Fadlih')),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.spaceEvenly,
          children: [
            Text(
              'Document Path:\n$documentPath',
              textAlign: TextAlign.center,
              style: const TextStyle(fontSize: 16),
            ),
            const Divider(),
            Text(
              'Temporary Path:\n$tempPath',
              textAlign: TextAlign.center,
              style: const TextStyle(fontSize: 16),
            ),
          ],
        ),
      ),
    );
  }
```

### Langkah 7: Run

Jalankan aplikasi. Anda akan melihat path absolut ke direktori dokumen dan cache aplikasi di perangkat Anda.

**Output Example:**
```
Document Path:
/data/user/0/com.example.store_data_fadlih/app_flutter/documents

Temporary Path:
/data/user/0/com.example.store_data_fadlih/cache
```

**Penjelasan Path:**
- Path berbeda untuk setiap platform (Android, iOS, etc)
- Package name included in path
- Platform-specific directory structure

### Soal 7

**Jawaban:**

Aplikasi berhasil mengakses dan menampilkan filesystem paths:

**Documents Directory:**
- Untuk menyimpan user files yang permanent
- Contoh usage: Database, user documents, saved data
- Path: `/data/user/0/{package_name}/app_flutter/documents`

**Temporary Directory:**
- Untuk menyimpan cache dan temporary files
- Contoh usage: Downloaded images, temp processing
- Path: `/data/user/0/{package_name}/cache`

**Platform Differences:**

| Platform | Documents | Temporary |
|----------|-----------|----------|
| Android | `app_flutter/documents` | `cache` |
| iOS | `Documents/` | `tmp/` |
| Windows | `AppData\Roaming` | `AppData\Local\Temp` |
| macOS | `Library/Application Support` | `Library/Caches` |

**Best Practices:**
- Documents: User-generated content, important data
- Temporary: Cache, downloads, thumbnails
- Cleanup temp directory periodically
- Handle storage permissions on Android
- Check available storage before write

---

# PRAKTIKUM 6

Praktikum ini melanjutkan dari Praktikum 5, berfokus pada akses file system untuk mengakses directories, menggunakan library dart:io untuk operasi file.

Setelah Anda menyelesaikan praktikum 5, Anda dapat melanjutkan praktikum 6 ini. Selesaikan langkah-langkah praktikum berikut ini menggunakan editor Visual Studio Code (VS Code) atau Android Studio atau code editor lain kesukaan Anda. Jawablah di laporan praktikum Anda pada setiap soal yang ada di beberapa langkah praktikum ini.

Perhatian: Diasumsikan Anda telah berhasil menyelesaikan Praktikum 5.

### Langkah 1: Lakukan Import dart:io

Di file main.dart, tambahkan import untuk pustaka dart:io.

```dart
import 'dart:io';
```

### Langkah 2: Tambahkan Variabel File dan Text

Di State class, tambahkan variabel myFile (dengan modifier late) dan fileText untuk menyimpan konten yang akan dibaca.

```dart
  late File myFile;
  String fileText = '';
```

### Langkah 3: Buat Method writeFile()

Buat method asinkron writeFile() yang menggunakan myFile.writeAsString() untuk menulis konten ke file. Kata ‘Margherita, Capricciosa, Napoli' silakan Anda ganti dengan Nama Lengkap dan NIM Anda.

```dart
Future<bool> writeFile() async {
  try {
    await myFile.writeAsString('Margherita, Capricciosa, Napoli');
    return true;
  } catch (e) {
    return false;
  }
}
```

### Langkah 4: Inisialisasi File dan Panggil writeFile() di initState()

Perbarui initState(): setelah getPaths() selesai, inisialisasi myFile dengan jalur lengkap di direktori dokumen, dan panggil writeFile().

```dart
  @override
  void initState() {
    super.initState();
    readAndWritePreference();
    getPaths().then((_) {
      myFile = File('$documentPath/pizzas.txt');
      writeFile();
    });
  }
```

### Langkah 5: Buat Method readFile()

Buat method asinkron readFile() yang menggunakan myFile.readAsString() untuk membaca konten file dan memperbarui fileText melalui setState().

```dart
  Future<bool> readFile() async {
    try {
      String fileContent = await myFile.readAsString();
      setState(() {
        fileText = fileContent;
      });
      return true;
    } catch (e) {
      return false;
    }
  }
```

### Langkah 6: Edit build() dan Tambahkan Tombol Baca

Di method build(), tambahkan ElevatedButton yang memanggil readFile() dan Text yang menampilkan fileText di bawahnya.

```dart
          children: [
            Text(
              'Document Path:\n$documentPath',
              textAlign: TextAlign.center,
              style: const TextStyle(fontSize: 14),
            ),
            const Divider(),
            Text(
              'Temporary Path:\n$tempPath',
              textAlign: TextAlign.center,
              style: const TextStyle(fontSize: 14),
            ),
            const Divider(),
            ElevatedButton(
              onPressed: () => readFile(),
              child: const Text('Read File'),
            ),
            Text(
              fileText,
              style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold, color: Colors.blue),
            ),
          ],
```

### Langkah 7: Run

Jalankan aplikasi. Setelah menekan tombol 'Read File', konten yang ditulis (Margherita, Capricciosa, Napoli) akan ditampilkan atau sesuai nama dan NIM Anda.

![akses file system direktori](./img/p6s8.jpg)

### Soal 8

Jelaskan maksud kode pada langkah 3 dan 7 !

- Langkah 3 (Menyimpan data):\
  Fungsi writeFile() digunakan untuk menyimpan teks "Margherita, Capricciosa, Napoli" ke dalam file secara asinkron.
  Jika proses penyimpanan berhasil, fungsi akan mengembalikan true.
  Jika terjadi kegagalan—misalnya muncul error—maka hal tersebut ditangani oleh blok catch, dan fungsi akan mengembalikan false.
- Langkah 7 (Membaca data):\
  Ketika pengguna menekan tombol ElevatedButton, sistem akan menjalankan
  fungsi readFile() untuk mengambil data yang telah disimpan sebelumnya.
  Data yang berhasil dibaca kemudian ditampilkan kembali pada antarmuka aplikasi.

Capture hasil praktikum Anda berupa GIF dan lampirkan di README.
Lalu lakukan commit dengan pesan "W13: Jawaban Soal 8".

---

# PRAKTIKUM 7

### Langkah 1: Tambahkan Dependensi

Tambahkan package flutter_secure_storage melalui Terminal.

```dart
flutter pub add flutter_secure_storage
```

### Langkah 2: Lakukan Import

Di main.dart, impor package yang diperlukan.

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
```

### Langkah 3: Tambahkan Variabel dan Controller

Di State class (\_MyHomePageState), tambahkan TextEditingController dan variabel untuk menyimpan kata sandi yang dibaca.

```dart
final pwdController = TextEditingController();
String myPass = '';
```

### Langkah 4: Inisialisasi Secure Storage

Di State class, inisialisasi FlutterSecureStorage dan tentukan kuncinya.

```dart
  final storage = const FlutterSecureStorage();
  final String myKey = "myPass";
```

### Langkah 5: Buat Method writeToSecureStorage()

Buat method asinkron untuk menulis data dari pwdController ke secure storage.

```dart
  Future<void> writeToSecureStorage() async {
    await storage.write(key: myKey, value: pwdController.text);
  }
```

### Langkah 6: Buat Method readFromSecureStorage()

Buat method asinkron untuk membaca data dari secure storage.

```dart
  Future<String> readFromSecureStorage() async {
    return await storage.read(key: myKey) ?? "";
  }
```

### Langkah 7: Edit build() untuk UI dan Logic

Perbarui method build() untuk menyertakan TextField dan dua ElevatedButton (Save Value dan Read Value). Hubungkan method save ke tombol Save Value.

```dart
// Di dalam body: Column children:
TextField(
  controller: pwdController,
),
ElevatedButton(child: const Text('Save Value'), onPressed: () {
  writeToSecureStorage();
}),
// ...
```

### Langkah 8: Hubungkan Read ke Tombol

Hubungkan method read ke tombol Read Value, perbarui myPass dan UI melalui setState().

```dart
            ElevatedButton(
              onPressed: () {
                writeToSecureStorage();
                pwdController.clear();
              },
              child: const Text('Save Value'),
            ),

            const SizedBox(height: 10),

            ElevatedButton(
              onPressed: () async {
                String value = await readFromSecureStorage();
                setState(() {
                  myPass = value;
                });
```

### Langkah 9: Run

Jalankan aplikasi. Masukkan teks, simpan, lalu baca kembali. Teks tersebut seharusnya ditampilkan, menandakan data telah disimpan dan diambil dengan aman.

**Testing Flow:**
1. Input: Ketik "MySecretPassword123" di TextField
2. Tap: "Save Value" button
3. Data encrypted dan disimpan
4. Tap: "Read Value" button
5. Data decrypted dan ditampilkan

### Soal 9

**Jawaban:**

Aplikasi berhasil mengimplementasikan secure storage untuk menyimpan data sensitif.

**Implementation menggunakan Flutter Secure Storage:**
- Data dienkripsi sebelum disimpan
- Platform-specific encryption (Keychain di iOS, EncryptedSharedPreferences di Android)
- API sederhana mirip SharedPreferences
- Cocok untuk menyimpan passwords, tokens, API keys

**Testing berhasil menunjukkan:**
- Data tersimpan dengan aman (encrypted)
- Data persist across app restarts
- Bisa dibaca kembali dengan benar (decrypted)
- Tidak bisa dibaca dari device storage secara langsung

**Best Practice:**
- Gunakan Secure Storage untuk sensitive data
- SharedPreferences untuk preferences biasa
- File storage untuk large data
- Database untuk structured data

---

## Kesimpulan

Codelab ini telah mengajarkan berbagai metode persistensi data di Flutter:

1. **JSON Serialization** - Parse dan convert JSON data
2. **Error Handling** - Handle inconsistent data dengan tryParse
3. **Constants** - Maintainable code dengan konstanta
4. **SharedPreferences** - Simple key-value storage
5. **Path Provider** - Access filesystem directories
6. **File I/O** - Read/write files
7. **Secure Storage** - Encrypted storage untuk data sensitif

**Nama**: Ahmad Fadlih Wahyu Sardana  
**NIM**: 2341720069  
**Kelas**: TI-3F / 03