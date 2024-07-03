```cpp
#include <windows.h>
#include <thread>
#include <chrono>
#include <iostream>

// Function to send space key
void sendSpaceKeyToWindow(const wchar_t* windowTitle) {
    // Find the window by its title
    HWND hwnd = FindWindow(NULL, windowTitle);
    if (!hwnd) {
        std::cerr << "Failed to find window!" << std::endl;
        return;
    }

    // Bring the window to the foreground
    SetForegroundWindow(hwnd);

    // Send space key
    PostMessage(hwnd, WM_KEYDOWN, VK_SPACE, 0);
    Sleep(5);
    PostMessage(hwnd, WM_KEYUP, VK_SPACE, 0);
}

int main() {
    // Send space key to the window with the title "libigl viewer"
    sendSpaceKeyToWindow(L"libigl viewer");

    // Wait for 3 seconds
    std::this_thread::sleep_for(std::chrono::seconds(3));

    // Send space key again to the window with the title "libigl viewer"
    sendSpaceKeyToWindow(L"libigl viewer");

    return 0;
}
