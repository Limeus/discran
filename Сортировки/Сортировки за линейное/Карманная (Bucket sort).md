Условие: пришли числа от 0 до 1 и они равномерно распределены на этом отрезке

Делим на n карманов (бакетов) и примерно в каждом из карманов будет по 1 числу
потом просто склейка за n 
![[Pasted image 20250622042909.png]]
![[Pasted image 20250622042824.png]]

```
#include <iostream>
#include <vector>
#include <algorithm> // для sort()

using namespace std;

// Функция сортировки
void bucketSort(vector<float>& arr) {
    int n = arr.size();

    // Шаг 1: Создаем карманы
    vector<vector<float>> buckets(n);

    // Шаг 2: Распределяем элементы по карманам
    for (float num : arr) {
        int bucketIndex = n * num; // Например, для [0..1): 0.78 → индекс 7
        buckets[bucketIndex].push_back(num);
    }

    // Шаг 3: Сортируем каждый карман
    for (int i = 0; i < n; i++) {
        sort(buckets[i].begin(), buckets[i].end());
    }

    // Шаг 4: Объединяем карманы обратно в исходный массив
    int index = 0;
    for (const auto& bucket : buckets) {
        for (float num : bucket) {
            arr[index++] = num;
        }
    }
}

// Основная функция
int main() {
    vector<float> arr = {0.78f, 0.17f, 0.39f, 0.26f, 0.72f, 0.94f, 0.21f};

    cout << "До сортировки:\n";
    for (float num : arr) cout << num << " ";
    cout << endl;

    bucketSort(arr);

    cout << "\nПосле сортировки:\n";
    for (float num : arr) cout << num << " ";
    cout << endl;

    return 0;
}
```