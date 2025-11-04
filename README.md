# 📌 Using Models Instead of Maps in Flutter

In Flutter/Dart, it is highly recommended to use **Models (classes)** instead of **raw Maps** when working with structured data (such as API responses, local storage objects, etc.).

---

## ✅ Why Models Are Better Than Maps?

| Feature | Using Maps | Using Models |
|---------|------------|--------------|
| **Type Safety** | ❌ No guarantees, runtime errors | ✅ Compile-time validation |
| **IDE Autocomplete** | ❌ No suggestions | ✅ Full auto-complete support |
| **Refactoring** | ❌ Hard to track field changes | ✅ Easy, compiler shows errors |
| **Null Safety** | ❌ Hard to control `null` | ✅ Built-in with Dart types |
| **JSON Serialization** | ❌ Repeated manual handling | ✅ `fromJson` / `toJson` methods |
| **Testing** | ❌ Hard to validate types | ✅ Easier test assertions |
| **State Management** | ❌ Not reliable | ✅ Recommended for BLoC, Provider, Riverpod |

---

## ❌ Example Using Map (NOT recommended)

```dart
Map<String, dynamic> user = {
  "name": "Moustafa",
  "age": 25,
};

// No type safety — this can fail at runtime
print(user["name"]);
✅ Example Using Model (Recommended)
dart
نسخ الكود
class User {
  final String name;
  final int age;

  User({required this.name, required this.age});

  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      name: json["name"],
      age: json["age"],
    );
  }

  Map<String, dynamic> toJson() {
    return {
      "name": name,
      "age": age,
    };
  }
}

void main() {
  Map<String, dynamic> jsonData = {"name": "Moustafa", "age": 25};
  User user = User.fromJson(jsonData);

  print(user.name); // ✅ Safe and typed
}
🚀 Recommended Enhancements
✅ Add copyWith
dart
نسخ الكود
User copyWith({String? name, int? age}) {
  return User(
    name: name ?? this.name,
    age: age ?? this.age,
  );
}
✅ Add Equatable (for comparing objects easily)
dart
نسخ الكود
import 'package:equatable/equatable.dart';

class User extends Equatable {
  final String name;
  final int age;

  const User({required this.name, required this.age});

  @override
  List<Object?> get props => [name, age];
}
🔥 Using Freezed (Best Practice)
dart
نسخ الكود
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user.freezed.dart';
part 'user.g.dart';

@freezed
class User with _$User {
  const factory User({
    required String name,
    required int age,
  }) = _User;

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
}
✅ Generates:

Model class

copyWith

toJson / fromJson

Comparison / equality

Immutability

📂 Folder Structure Example
markdown
نسخ الكود
lib/
 └── models/
     └── user.dart
 └── services/
     └── api_service.dart
 └── screens/
     └── user_screen.dart
📝 Conclusion
✔ Models = Clean, safe, maintainable code
✔ Maps = Quick & dirty, unsafe, debugging hell
✔ Use models always when handling structured data


## 🎯 الهدف العام من المشروع

إظهار فكرة استخدام **Models بدل Maps** في مشروع Flutter حقيقي، وليس مجرد مثال داخل `main.dart`.

يعني بدل ما تتعامل مع JSON كـ:

```dart
Map<String, dynamic>
في كل مكان داخل الكود ➜
تتعامل مع كلاس مخصص يمثل البيانات مثل:

dart
نسخ الكود
User user = User.fromJson(jsonData);
🧠 الغرض من كل ملف داخل المشروع
الملف الغرض منه
main.dart نقطة تشغيل التطبيق وتحديد أول شاشة تعرض للمستخدم.
models/user.dart تعريف الـ Model بدل Map، مع fromJson و toJson.
services/api_service.dart مسؤول عن جلب البيانات من API وتحويلها إلى Model.
utils/endpoints.dart مكان مخصص لتخزين روابط API بدل تكرارها داخل الكود.
screens/user_screen.dart واجهة المستخدم التي تعرض البيانات على الشاشة.
widgets/loading_widget.dart ويدجت مخصص للتحميل بدل تكرار CircularProgressIndicator.

✅ لماذا نستخدم هذا التقسيم؟
1️⃣ تنظيم الكود (Separation of Concerns)
كل ملف له وظيفة محددة → أسهل في الصيانة والتحكم والتوسع.

2️⃣ Models = أمان + احترافية
❌ map["name"] ممكن ترجع null أو يحصل typo
✅ user.name مضمون، Typing مضبوط + IDE autocomplete

3️⃣ سهولة التطوير مستقبلاً
لو حبيت تضيف phone, address, image ➜ تعدل داخل user.dart فقط ✅
مش محتاج تدور على Maps متكررة داخل الكود.

4️⃣ قابلية التوسع
يمكنك إضافة:

Auth Service

Products Service

Repository Pattern
بدون ما يتحول المشروع لفوضى.

🧩 مثال سريع لتوضيح الفرق
❌ بدون Model (خطر + غير منظم)
dart
نسخ الكود
print(data["name"]); // لو فيه typo أو null → كراش
✅ مع Model (آمن + نظيف)
dart
نسخ الكود
print(user.name); // مضمونة لأنها String مع Type Safety
📌 الخلاصة
✅ التوقف عن استخدام Maps مباشرة
✅ استبدالها بـ Models منظمة ومحكومة بالأنواع
✅ فصل الـ API عن الـ UI
✅ كود نظيف، قابل للتوسّع، احترافي
