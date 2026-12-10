# Calculate-Average-
#include <iostream>
using namespace std;

double average(int arr[], int size) {
    int sum = 0;
    for (int i = 0; i < size; i++) {
        sum += arr[i];
    }
    return (double)sum / size;
}

int main() {
    int nums[] = {3, 7, 11, 5};
    cout << average(nums, 4) << endl;
    return 0;
}

//Output
6.5
