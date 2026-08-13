#include <iostream>
#include <windows.h>
#include <string>
void square(int side) {
   int result = side* side;
    std::cout << "Первая функция: " << result << std::endl;
}
void square(int width, int height) {
   int result = width* height;
    std::cout << "Вторая функция: " << result << std::endl;
}
int main() {
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);
    square(5);
    square(4, 6);
    return 0;
}
