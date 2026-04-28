# Tech Task Manager

برنامج بسيط لإدارة المهام التقنية باستخدام C++

## الميزات
- ✅ إضافة مهام جديدة
- ✅ عرض قائمة المهام
- ✅ تحديد أولويات المهام (عالية/منخفضة)

## المتطلبات
- C++ Compiler (GCC, Clang, MSVC)
- Standard Library support

## كيفية التشغيل

```bash
# ترجمة البرنامج
g++ -o task-manager main.cpp

# تشغيل البرنامج
./task-manager
```

## الاستخدام
1. اختر **1** لإضافة مهمة جديدة
2. اختر **2** لعرض جميع المهام
3. اختر **3** للخروج من البرنامج

## الهيكل
```
struct Task {
    int id;           // معرّف المهمة
    string title;     // عنوان المهمة
    string priority;  // الأولوية (High/Low)
};
```

## الترخيص
MIT License
