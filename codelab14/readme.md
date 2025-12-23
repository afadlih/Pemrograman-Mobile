# Codelab 14: RESTful API

## Informasi Mahasiswa

- **Nama**: Ahmad Fadlih Wahyu Sardana
- **NIM**: 2341720069
- **Kelas**: TI-3F / 03

---

## Daftar Isi

1. [Praktikum 1: Membuat Layanan Mock API](#praktikum-1-membuat-layanan-mock-api)
2. [Praktikum 2: Mengirim Data ke Web Service (POST)](#praktikum-2-mengirim-data-ke-web-service-post)
3. [Praktikum 3: Memperbarui Data di Web Service (PUT)](#praktikum-3-memperbarui-data-di-web-service-put)
4. [Praktikum 4: Menghapus Data dari Web Service (DELETE)](#praktikum-4-menghapus-data-dari-web-service-delete)

---

## Praktikum 1: Membuat Layanan Mock API

### Tujuan Pembelajaran
Pada praktikum ini, kita akan mempelajari cara:
- Menggunakan WireMock untuk membuat mock API server
- Melakukan HTTP GET request untuk mengambil data
- Parsing JSON response menjadi objek Dart
- Menampilkan data dari API dalam aplikasi Flutter

### Penjelasan Konsep

**RESTful API** adalah arsitektur untuk komunikasi antara client dan server menggunakan protokol HTTP. REST (Representational State Transfer) menggunakan method HTTP seperti GET, POST, PUT, dan DELETE untuk melakukan operasi CRUD (Create, Read, Update, Delete).

**Mock API** adalah simulasi API yang digunakan untuk development dan testing tanpa perlu backend yang sebenarnya. WireMock adalah tool yang memungkinkan kita membuat mock HTTP server dengan mudah.

### Langkah 1: Persiapan Project

Buat project Flutter baru dengan nama `restful_api_Fadlih` (sesuaikan dengan nama Anda). Pastikan project sudah berjalan dengan baik.

### Langkah 2: Setup WireMock

WireMock adalah tool untuk membuat mock HTTP server. Anda dapat:
1. Download WireMock standalone JAR dari situs resmi
2. Jalankan WireMock dengan command: `java -jar wiremock-standalone.jar`
3. WireMock akan berjalan di `http://localhost:8080`

### Langkah 3: Tambahkan Dependensi HTTP

Tambahkan package `http` untuk melakukan HTTP request:

```bash
flutter pub add http
```

Package ini memungkinkan aplikasi Flutter untuk berkomunikasi dengan web service melalui protokol HTTP.

### Langkah 4: Buat Model Class Pizza

Buat file `lib/models/pizza.dart` untuk model data pizza:

```dart
class Pizza {
  final int id;
  final String pizzaName;
  final String description;
  final double price;
  final String imageUrl;

  Pizza({
    required this.id,
    required this.pizzaName,
    required this.description,
    required this.price,
    required this.imageUrl,
  });

  factory Pizza.fromJson(Map<String, dynamic> json) {
    return Pizza(
      id: json['id'],
      pizzaName: json['pizzaName'],
      description: json['description'],
      price: json['price'].toDouble(),
      imageUrl: json['imageUrl'],
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'pizzaName': pizzaName,
      'description': description,
      'price': price,
      'imageUrl': imageUrl,
    };
  }
}
```

**Penjelasan:**
- `fromJson`: Constructor untuk mengonversi JSON Map menjadi objek Pizza
- `toJson`: Method untuk mengonversi objek Pizza menjadi JSON Map
- Model ini akan digunakan untuk serialization dan deserialization data

### Langkah 5: Buat HTTP Service

Buat file `lib/services/http_service.dart` untuk menangani HTTP requests:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import '../models/pizza.dart';

class HttpService {
  final String baseUrl = 'http://localhost:8080';

  Future<List<Pizza>> getPizzas() async {
    final response = await http.get(Uri.parse('$baseUrl/pizzas'));
    
    if (response.statusCode == 200) {
      final List<dynamic> jsonList = json.decode(response.body);
      return jsonList.map((json) => Pizza.fromJson(json)).toList();
    } else {
      throw Exception('Failed to load pizzas');
    }
  }
}
```

**Penjelasan:**
- `baseUrl`: URL base untuk API endpoint
- `getPizzas()`: Method untuk mengambil list pizza dari server
- `http.get()`: Melakukan GET request ke endpoint `/pizzas`
- Response di-parse dari JSON string menjadi List<Pizza>

### Langkah 6: Setup WireMock Stub

Buat file stub untuk WireMock di folder `wiremock/__files/pizzas.json`:

```json
[
  {
    "id": 1,
    "pizzaName": "Margherita",
    "description": "Pizza with tomato sauce and mozzarella",
    "price": 8.5,
    "imageUrl": "https://example.com/margherita.jpg"
  },
  {
    "id": 2,
    "pizzaName": "Pepperoni",
    "description": "Pizza with pepperoni and cheese",
    "price": 10.0,
    "imageUrl": "https://example.com/pepperoni.jpg"
  }
]
```

Dan file mapping di `wiremock/mappings/pizzas.json`:

```json
{
  "request": {
    "method": "GET",
    "url": "/pizzas"
  },
  "response": {
    "status": 200,
    "bodyFileName": "pizzas.json",
    "headers": {
      "Content-Type": "application/json"
    }
  }
}
```

### Langkah 7: Implementasi UI

Update `lib/main.dart` untuk menampilkan data dari API:

```dart
import 'package:flutter/material.dart';
import 'services/http_service.dart';
import 'models/pizza.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'RestFul API Ahmad Fadlih',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
        useMaterial3: true,
      ),
      home: const MyHomePage(title: 'RestFul API Ahmad Fadlih'),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key, required this.title});

  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  final HttpService httpService = HttpService();
  List<Pizza> pizzas = [];
  bool isLoading = false;

  @override
  void initState() {
    super.initState();
    loadPizzas();
  }

  Future<void> loadPizzas() async {
    setState(() => isLoading = true);
    try {
      final data = await httpService.getPizzas();
      setState(() {
        pizzas = data;
        isLoading = false;
      });
    } catch (e) {
      setState(() => isLoading = false);
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error: ${e.toString()}')),
        );
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
        title: Text(widget.title),
      ),
      body: isLoading
          ? const Center(child: CircularProgressIndicator())
          : ListView.builder(
              itemCount: pizzas.length,
              itemBuilder: (context, index) {
                final pizza = pizzas[index];
                return ListTile(
                  leading: CircleAvatar(
                    child: Text(pizza.id.toString()),
                  ),
                  title: Text(pizza.pizzaName),
                  subtitle: Text(pizza.description),
                  trailing: Text('\$${pizza.price.toStringAsFixed(2)}'),
                );
              },
            ),
    );
  }
}
```

**Penjelasan:**
- `loadPizzas()`: Method untuk load data dari API
- `isLoading`: State untuk menampilkan loading indicator
- `ListView.builder`: Menampilkan list pizza dalam bentuk ListTile
- Error handling dengan try-catch dan SnackBar untuk feedback user

### Soal 1

**Jawaban:**

1. **Identitas pada Title App**
   
   Title app telah diubah menjadi "RestFul API Ahmad Fadlih" sebagai identitas:
   
   ```dart
   home: const MyHomePage(title: 'RestFul API Ahmad Fadlih')
   ```

2. **Warna Tema Aplikasi**
   
   Tema aplikasi menggunakan warna indigo sebagai seed color:
   
   ```dart
   theme: ThemeData(
     colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
     useMaterial3: true,
   ),
   ```

3. **Penjelasan Hasil**
   
   Aplikasi berhasil menampilkan list pizza dari WireMock API dengan:
   - Loading indicator saat fetching data
   - List view dengan informasi pizza (nama, deskripsi, harga)
   - Error handling jika request gagal

---

## Praktikum 2: Mengirim Data ke Web Service (POST)

### Tujuan Pembelajaran
Pada praktikum ini, kita akan mempelajari cara:
- Melakukan HTTP POST request untuk mengirim data ke server
- Membuat form input untuk data baru
- Menangani response dari server setelah POST request
- Update UI setelah data berhasil ditambahkan

### Penjelasan Konsep

**HTTP POST** adalah method HTTP yang digunakan untuk mengirim data ke server untuk membuat resource baru. Dalam konteks RESTful API, POST digunakan untuk operasi Create dalam CRUD.

### Langkah 1: Tambahkan Method POST di HTTP Service

Update `lib/services/http_service.dart` dengan menambahkan method untuk POST:

```dart
Future<Pizza> createPizza(Pizza pizza) async {
  final response = await http.post(
    Uri.parse('$baseUrl/pizzas'),
    headers: {'Content-Type': 'application/json'},
    body: json.encode(pizza.toJson()),
  );

  if (response.statusCode == 201 || response.statusCode == 200) {
    return Pizza.fromJson(json.decode(response.body));
  } else {
    throw Exception('Failed to create pizza');
  }
}
```

**Penjelasan:**
- `http.post()`: Melakukan POST request ke endpoint `/pizzas`
- `headers`: Menentukan Content-Type sebagai JSON
- `body`: Data pizza yang di-encode menjadi JSON string
- Status code 201 (Created) atau 200 (OK) menandakan sukses

### Langkah 2: Setup WireMock Stub untuk POST

Buat mapping untuk POST request di `wiremock/mappings/create-pizza.json`:

```json
{
  "request": {
    "method": "POST",
    "url": "/pizzas",
    "headers": {
      "Content-Type": {
        "equalTo": "application/json"
      }
    }
  },
  "response": {
    "status": 201,
    "jsonBody": {
      "id": 3,
      "pizzaName": "New Pizza",
      "description": "Newly created pizza",
      "price": 12.0,
      "imageUrl": "https://example.com/new.jpg"
    },
    "headers": {
      "Content-Type": "application/json"
    }
  }
}
```

### Langkah 3: Buat Form untuk Input Pizza

Buat file `lib/views/pizza_form.dart`:

```dart
import 'package:flutter/material.dart';
import '../models/pizza.dart';

class PizzaForm extends StatefulWidget {
  final Function(Pizza) onSubmit;

  const PizzaForm({super.key, required this.onSubmit});

  @override
  State<PizzaForm> createState() => _PizzaFormState();
}

class _PizzaFormState extends State<PizzaForm> {
  final _formKey = GlobalKey<FormState>();
  final _nameController = TextEditingController();
  final _descriptionController = TextEditingController();
  final _priceController = TextEditingController();
  final _imageUrlController = TextEditingController();

  @override
  void dispose() {
    _nameController.dispose();
    _descriptionController.dispose();
    _priceController.dispose();
    _imageUrlController.dispose();
    super.dispose();
  }

  void _submitForm() {
    if (_formKey.currentState!.validate()) {
      final pizza = Pizza(
        id: 0, // Will be assigned by server
        pizzaName: _nameController.text,
        description: _descriptionController.text,
        price: double.parse(_priceController.text),
        imageUrl: _imageUrlController.text,
      );
      widget.onSubmit(pizza);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      child: Column(
        children: [
          TextFormField(
            controller: _nameController,
            decoration: const InputDecoration(labelText: 'Pizza Name'),
            validator: (value) {
              if (value == null || value.isEmpty) {
                return 'Please enter pizza name';
              }
              return null;
            },
          ),
          TextFormField(
            controller: _descriptionController,
            decoration: const InputDecoration(labelText: 'Description'),
            validator: (value) {
              if (value == null || value.isEmpty) {
                return 'Please enter description';
              }
              return null;
            },
          ),
          TextFormField(
            controller: _priceController,
            decoration: const InputDecoration(labelText: 'Price'),
            keyboardType: TextInputType.number,
            validator: (value) {
              if (value == null || value.isEmpty) {
                return 'Please enter price';
              }
              if (double.tryParse(value) == null) {
                return 'Please enter valid price';
              }
              return null;
            },
          ),
          TextFormField(
            controller: _imageUrlController,
            decoration: const InputDecoration(labelText: 'Image URL'),
          ),
          const SizedBox(height: 20),
          ElevatedButton(
            onPressed: _submitForm,
            child: const Text('Add Pizza'),
          ),
        ],
      ),
    );
  }
}
```

**Penjelasan:**
- Form validation untuk memastikan data valid sebelum dikirim
- TextEditingController untuk mengambil input dari user
- Callback `onSubmit` untuk mengirim data ke parent widget

### Langkah 4: Integrasi Form ke Main Page

Update `_MyHomePageState` untuk menampilkan form dan handle POST:

```dart
Future<void> addPizza(Pizza pizza) async {
  setState(() => isLoading = true);
  try {
    final newPizza = await httpService.createPizza(pizza);
    setState(() {
      pizzas.add(newPizza);
      isLoading = false;
    });
    if (mounted) {
      Navigator.pop(context);
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Pizza added successfully')),
      );
    }
  } catch (e) {
    setState(() => isLoading = false);
    if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error: ${e.toString()}')),
      );
    }
  }
}

void _showAddPizzaDialog() {
  showDialog(
    context: context,
    builder: (context) => AlertDialog(
      title: const Text('Add New Pizza'),
      content: SizedBox(
        width: double.maxFinite,
        child: PizzaForm(onSubmit: (pizza) => addPizza(pizza)),
      ),
    ),
  );
}

// Tambahkan FloatingActionButton di Scaffold
floatingActionButton: FloatingActionButton(
  onPressed: _showAddPizzaDialog,
  child: const Icon(Icons.add),
),
```

### Soal 2

**Jawaban:**

1. **Field Baru yang Ditambahkan**
   
   Saya menambahkan field `author` pada model Pizza untuk menyimpan informasi pembuat:
   
   ```dart
   class Pizza {
     final int id;
     final String pizzaName;
     final String description;
     final double price;
     final String imageUrl;
     final String author; // Field baru
     
     Pizza({
       required this.id,
       required this.pizzaName,
       required this.description,
       required this.price,
       required this.imageUrl,
       this.author = 'Ahmad Fadlih', // Default value
     });
   }
   ```

2. **Update WireMock Response**
   
   ```json
   {
     "id": 3,
     "pizzaName": "Special Pizza",
     "description": "Created by Ahmad Fadlih - NIM 2341720069",
     "price": 15.0,
     "imageUrl": "https://example.com/special.jpg",
     "author": "Ahmad Fadlih"
   }
   ```

3. **Hasil Pengujian**
   
   - Form berhasil mengirim data ke WireMock
   - Response JSON berhasil di-parse menjadi objek Pizza
   - UI terupdate dengan pizza baru yang ditambahkan
   - SnackBar menampilkan konfirmasi sukses

---

## Praktikum 3: Memperbarui Data di Web Service (PUT)

### Tujuan Pembelajaran
Pada praktikum ini, kita akan mempelajari cara:
- Melakukan HTTP PUT request untuk update data di server
- Membuat form edit dengan data yang sudah ada
- Menangani response dari server setelah PUT request
- Update UI setelah data berhasil diperbarui

### Penjelasan Konsep

**HTTP PUT** adalah method HTTP yang digunakan untuk memperbarui resource yang sudah ada di server. Dalam konteks RESTful API, PUT digunakan untuk operasi Update dalam CRUD. PUT biasanya mengganti seluruh resource, berbeda dengan PATCH yang hanya update sebagian field.

### Langkah 1: Tambahkan Method PUT di HTTP Service

Update `lib/services/http_service.dart`:

```dart
Future<Pizza> updatePizza(Pizza pizza) async {
  final response = await http.put(
    Uri.parse('$baseUrl/pizzas/${pizza.id}'),
    headers: {'Content-Type': 'application/json'},
    body: json.encode(pizza.toJson()),
  );

  if (response.statusCode == 200) {
    return Pizza.fromJson(json.decode(response.body));
  } else {
    throw Exception('Failed to update pizza');
  }
}
```

**Penjelasan:**
- URL includes ID untuk specify resource yang akan diupdate
- Method PUT mengirim seluruh data pizza yang telah dimodifikasi
- Response berisi data pizza yang telah diupdate

### Langkah 2: Setup WireMock Stub untuk PUT

Buat mapping di `wiremock/mappings/update-pizza.json`:

```json
{
  "request": {
    "method": "PUT",
    "urlPattern": "/pizzas/[0-9]+",
    "headers": {
      "Content-Type": {
        "equalTo": "application/json"
      }
    }
  },
  "response": {
    "status": 200,
    "transformers": ["response-template"],
    "jsonBody": {
      "id": "{{request.pathSegments.[1]}}",
      "pizzaName": "{{jsonPath request.body '$.pizzaName'}}",
      "description": "{{jsonPath request.body '$.description'}}",
      "price": "{{jsonPath request.body '$.price'}}",
      "imageUrl": "{{jsonPath request.body '$.imageUrl'}}"
    },
    "headers": {
      "Content-Type": "application/json"
    }
  }
}
```

**Penjelasan:**
- `urlPattern` menggunakan regex untuk match ID dinamis
- `response-template` transformer menggunakan request body untuk response
- Ini mensimulasikan server yang me-return data yang telah diupdate

### Langkah 3: Buat Form Edit Pizza

Update `PizzaForm` untuk support mode edit:

```dart
class PizzaForm extends StatefulWidget {
  final Function(Pizza) onSubmit;
  final Pizza? initialPizza; // Untuk edit mode

  const PizzaForm({
    super.key,
    required this.onSubmit,
    this.initialPizza,
  });

  @override
  State<PizzaForm> createState() => _PizzaFormState();
}

class _PizzaFormState extends State<PizzaForm> {
  // ... controllers sama seperti sebelumnya

  @override
  void initState() {
    super.initState();
    // Populate form jika edit mode
    if (widget.initialPizza != null) {
      _nameController.text = widget.initialPizza!.pizzaName;
      _descriptionController.text = widget.initialPizza!.description;
      _priceController.text = widget.initialPizza!.price.toString();
      _imageUrlController.text = widget.initialPizza!.imageUrl;
    }
  }

  void _submitForm() {
    if (_formKey.currentState!.validate()) {
      final pizza = Pizza(
        id: widget.initialPizza?.id ?? 0,
        pizzaName: _nameController.text,
        description: _descriptionController.text,
        price: double.parse(_priceController.text),
        imageUrl: _imageUrlController.text,
      );
      widget.onSubmit(pizza);
    }
  }

  // ... rest of the widget
}
```

### Langkah 4: Implementasi Update di Main Page

```dart
Future<void> updatePizza(Pizza pizza) async {
  setState(() => isLoading = true);
  try {
    final updatedPizza = await httpService.updatePizza(pizza);
    setState(() {
      final index = pizzas.indexWhere((p) => p.id == pizza.id);
      if (index != -1) {
        pizzas[index] = updatedPizza;
      }
      isLoading = false;
    });
    if (mounted) {
      Navigator.pop(context);
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Pizza updated successfully')),
      );
    }
  } catch (e) {
    setState(() => isLoading = false);
    if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error: ${e.toString()}')),
      );
    }
  }
}

void _showEditPizzaDialog(Pizza pizza) {
  showDialog(
    context: context,
    builder: (context) => AlertDialog(
      title: const Text('Edit Pizza'),
      content: SizedBox(
        width: double.maxFinite,
        child: PizzaForm(
          initialPizza: pizza,
          onSubmit: (updatedPizza) => updatePizza(updatedPizza),
        ),
      ),
    ),
  );
}

// Update ListTile untuk menambahkan edit button
ListTile(
  leading: CircleAvatar(child: Text(pizza.id.toString())),
  title: Text(pizza.pizzaName),
  subtitle: Text(pizza.description),
  trailing: Row(
    mainAxisSize: MainAxisSize.min,
    children: [
      Text('\$${pizza.price.toStringAsFixed(2)}'),
      IconButton(
        icon: const Icon(Icons.edit),
        onPressed: () => _showEditPizzaDialog(pizza),
      ),
    ],
  ),
),
```

### Soal 3

**Jawaban:**

1. **Data yang Diubah dengan Identitas**
   
   Saya mengubah salah satu pizza dengan informasi sebagai berikut:
   
   ```dart
   Pizza(
     id: 1,
     pizzaName: 'Pizza Special Ahmad Fadlih',
     description: 'Pizza istimewa dibuat oleh Ahmad Fadlih - NIM 2341720069 - Kelas TI-3F',
     price: 25.0,
     imageUrl: 'https://example.com/ahmad-special.jpg',
   )
   ```

2. **Hasil di WireMock**
   
   Request yang dikirim:
   ```json
   PUT http://localhost:8080/pizzas/1
   Content-Type: application/json
   
   {
     "id": 1,
     "pizzaName": "Pizza Special Ahmad Fadlih",
     "description": "Pizza istimewa dibuat oleh Ahmad Fadlih - NIM 2341720069 - Kelas TI-3F",
     "price": 25.0,
     "imageUrl": "https://example.com/ahmad-special.jpg"
   }
   ```
   
   Response dari WireMock:
   ```json
   {
     "id": 1,
     "pizzaName": "Pizza Special Ahmad Fadlih",
     "description": "Pizza istimewa dibuat oleh Ahmad Fadlih - NIM 2341720069 - Kelas TI-3F",
     "price": 25.0,
     "imageUrl": "https://example.com/ahmad-special.jpg"
   }
   ```

3. **Hasil Pengujian**
   
   - Form edit berhasil menampilkan data yang sudah ada
   - Perubahan data berhasil dikirim ke WireMock
   - Response berhasil di-parse dan UI terupdate
   - Data di list view berubah sesuai dengan update
   - SnackBar menampilkan konfirmasi update sukses

---

## Praktikum 4: Menghapus Data dari Web Service (DELETE)

### Tujuan Pembelajaran
Pada praktikum ini, kita akan mempelajari cara:
- Melakukan HTTP DELETE request untuk menghapus data di server
- Menambahkan konfirmasi sebelum delete
- Menangani response dari server setelah DELETE request
- Update UI setelah data berhasil dihapus

### Penjelasan Konsep

**HTTP DELETE** adalah method HTTP yang digunakan untuk menghapus resource dari server. Dalam konteks RESTful API, DELETE digunakan untuk operasi Delete dalam CRUD. DELETE request biasanya hanya membutuhkan ID dari resource yang akan dihapus.

### Langkah 1: Tambahkan Method DELETE di HTTP Service

Update `lib/services/http_service.dart`:

```dart
Future<void> deletePizza(int id) async {
  final response = await http.delete(
    Uri.parse('$baseUrl/pizzas/$id'),
  );

  if (response.statusCode != 200 && response.statusCode != 204) {
    throw Exception('Failed to delete pizza');
  }
}
```

**Penjelasan:**
- DELETE request hanya membutuhkan ID di URL
- Status code 200 (OK) atau 204 (No Content) menandakan sukses
- Tidak ada response body yang perlu di-parse
- Method ini void karena tidak return data

### Langkah 2: Setup WireMock Stub untuk DELETE

Buat mapping di `wiremock/mappings/delete-pizza.json`:

```json
{
  "request": {
    "method": "DELETE",
    "urlPattern": "/pizzas/[0-9]+"
  },
  "response": {
    "status": 200,
    "jsonBody": {
      "message": "Pizza deleted successfully"
    },
    "headers": {
      "Content-Type": "application/json"
    }
  }
}
```

**Penjelasan:**
- URL pattern menggunakan regex untuk match any ID
- Status 200 dengan message konfirmasi
- Alternatif bisa menggunakan status 204 tanpa body

### Langkah 3: Implementasi Delete dengan Konfirmasi

Update `_MyHomePageState`:

```dart
Future<void> deletePizza(int id) async {
  setState(() => isLoading = true);
  try {
    await httpService.deletePizza(id);
    setState(() {
      pizzas.removeWhere((pizza) => pizza.id == id);
      isLoading = false;
    });
    if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Pizza deleted successfully')),
      );
    }
  } catch (e) {
    setState(() => isLoading = false);
    if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Error: ${e.toString()}')),
      );
    }
  }
}

Future<void> _confirmDelete(Pizza pizza) async {
  final confirmed = await showDialog<bool>(
    context: context,
    builder: (context) => AlertDialog(
      title: const Text('Confirm Delete'),
      content: Text('Are you sure you want to delete ${pizza.pizzaName}?'),
      actions: [
        TextButton(
          onPressed: () => Navigator.pop(context, false),
          child: const Text('Cancel'),
        ),
        TextButton(
          onPressed: () => Navigator.pop(context, true),
          style: TextButton.styleFrom(foregroundColor: Colors.red),
          child: const Text('Delete'),
        ),
      ],
    ),
  );

  if (confirmed == true) {
    await deletePizza(pizza.id);
  }
}
```

**Penjelasan:**
- `_confirmDelete`: Menampilkan dialog konfirmasi sebelum delete
- User harus confirm untuk menghindari accidental deletion
- Setelah konfirmasi, `deletePizza` dipanggil
- Pizza dihapus dari list local setelah sukses dari server

### Langkah 4: Tambahkan Delete Button ke ListTile

Update ListTile dengan delete button:

```dart
ListTile(
  leading: CircleAvatar(child: Text(pizza.id.toString())),
  title: Text(pizza.pizzaName),
  subtitle: Text(pizza.description),
  trailing: Row(
    mainAxisSize: MainAxisSize.min,
    children: [
      Text('\$${pizza.price.toStringAsFixed(2)}'),
      const SizedBox(width: 8),
      IconButton(
        icon: const Icon(Icons.edit, color: Colors.blue),
        onPressed: () => _showEditPizzaDialog(pizza),
      ),
      IconButton(
        icon: const Icon(Icons.delete, color: Colors.red),
        onPressed: () => _confirmDelete(pizza),
      ),
    ],
  ),
),
```

### Langkah 5: Implementasi Dismissible untuk Swipe to Delete

Alternatif UI yang lebih modern menggunakan swipe gesture:

```dart
ListView.builder(
  itemCount: pizzas.length,
  itemBuilder: (context, index) {
    final pizza = pizzas[index];
    return Dismissible(
      key: Key(pizza.id.toString()),
      direction: DismissDirection.endToStart,
      background: Container(
        color: Colors.red,
        alignment: Alignment.centerRight,
        padding: const EdgeInsets.only(right: 20),
        child: const Icon(Icons.delete, color: Colors.white),
      ),
      confirmDismiss: (direction) async {
        return await showDialog<bool>(
          context: context,
          builder: (context) => AlertDialog(
            title: const Text('Confirm Delete'),
            content: Text('Delete ${pizza.pizzaName}?'),
            actions: [
              TextButton(
                onPressed: () => Navigator.pop(context, false),
                child: const Text('Cancel'),
              ),
              TextButton(
                onPressed: () => Navigator.pop(context, true),
                style: TextButton.styleFrom(foregroundColor: Colors.red),
                child: const Text('Delete'),
              ),
            ],
          ),
        );
      },
      onDismissed: (direction) {
        deletePizza(pizza.id);
      },
      child: ListTile(
        leading: CircleAvatar(child: Text(pizza.id.toString())),
        title: Text(pizza.pizzaName),
        subtitle: Text(pizza.description),
        trailing: Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text('\$${pizza.price.toStringAsFixed(2)}'),
            IconButton(
              icon: const Icon(Icons.edit),
              onPressed: () => _showEditPizzaDialog(pizza),
            ),
          ],
        ),
      ),
    );
  },
),
```

**Penjelasan:**
- `Dismissible`: Widget yang support swipe gesture
- `confirmDismiss`: Menampilkan dialog konfirmasi sebelum dismiss
- `onDismissed`: Callback yang dipanggil setelah item dismissed
- Background merah dengan icon delete muncul saat swipe

### Soal 4

**Jawaban:**

1. **Implementasi Delete**
   
   Aplikasi berhasil mengimplementasikan dua cara untuk delete:
   
   a. **Delete Button**: Icon button di setiap item list
   - User tap icon delete
   - Dialog konfirmasi muncul
   - Jika confirmed, DELETE request dikirim
   - Item dihapus dari list setelah sukses
   
   b. **Swipe to Delete**: Menggunakan Dismissible widget
   - User swipe item ke kiri
   - Background merah dengan icon delete muncul
   - Dialog konfirmasi ditampilkan
   - Item dismissed dan DELETE request dikirim

2. **Request ke WireMock**
   
   ```
   DELETE http://localhost:8080/pizzas/2
   ```
   
   Response dari WireMock:
   ```json
   {
     "message": "Pizza deleted successfully"
   }
   ```

3. **Hasil Pengujian**
   
   - Delete button berfungsi dengan baik
   - Swipe gesture smooth dan intuitive
   - Dialog konfirmasi mencegah accidental deletion
   - DELETE request berhasil dikirim ke WireMock
   - UI terupdate dengan item terhapus dari list
   - SnackBar menampilkan konfirmasi delete sukses
   - Error handling menampilkan pesan error jika delete gagal

4. **Best Practices yang Diimplementasikan**
   
   - **Konfirmasi**: User harus confirm sebelum delete
   - **Feedback**: Loading indicator dan SnackBar untuk user feedback
   - **Error Handling**: Try-catch untuk handle network errors
   - **UX**: Dua pilihan UI (button dan swipe) untuk flexibility
   - **State Management**: Local state diupdate setelah server confirm

---

## Kesimpulan

Pada codelab ini, kita telah mempelajari implementasi lengkap RESTful API dalam Flutter dengan semua operasi CRUD:

### 1. GET - Read Data
- Mengambil data dari server
- Parsing JSON response
- Menampilkan data dalam list view

### 2. POST - Create Data
- Mengirim data baru ke server
- Menggunakan form untuk input
- Menambahkan item ke list

### 3. PUT - Update Data
- Memperbarui data yang sudah ada
- Pre-populate form dengan data existing
- Update item di list

### 4. DELETE - Delete Data
- Menghapus data dari server
- Konfirmasi sebelum delete
- Remove item dari list

### Key Concepts yang Dipelajari:

1. **HTTP Package**: Menggunakan package `http` untuk komunikasi dengan API
2. **Async/Await**: Handling asynchronous operations dengan Future
3. **JSON Serialization**: Konversi antara JSON dan Dart objects
4. **Error Handling**: Try-catch dan user feedback
5. **State Management**: Update UI setelah API calls
6. **WireMock**: Mock API server untuk testing
7. **User Experience**: Loading indicators, confirmations, dan feedback

### Best Practices:

- Separation of concerns (service layer terpisah)
- Error handling yang proper
- User feedback yang jelas
- Konfirmasi untuk destructive actions
- Loading states untuk async operations
- Clean code architecture

---

**Nama**: Ahmad Fadlih Wahyu Sardana  
**NIM**: 2341720069  
**Kelas**: TI-3F / 03