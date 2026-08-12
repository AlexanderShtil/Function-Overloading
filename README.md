#include <iostream>
#include <windows.h>
#include <string>
void square(int side) {
    side* side;
    std::cout << "Первая функция: " << side << std::endl;
}
void square(int width, int height) {
    width* height;
    std::cout << "Вторая функция: " << width << height << std::endl;
}
int main() {
    SetConsoleCP(1251);
    SetConsoleOutputCP(1251);
    square(5);
    square(4, 6);
    return 0;
}
