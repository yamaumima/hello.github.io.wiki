#include <iostream>
#include <thread>
#include <chrono>
#include <windows.h>

struct EnumData
{
	const wchar_t* targetTitle;
	bool foundWindow;
};

BOOL CALLBACK EnumWindowsProc(HWND hwnd, LPARAM lParam)
{
	EnumData* data = reinterpret_cast<EnumData*>(lParam);
	wchar_t windowTitle[256];

	// Get the window title
	GetWindowText(hwnd, windowTitle, sizeof(windowTitle) / sizeof(wchar_t));

	// Check if the window title matches the target title
	if (wcscmp(windowTitle, data->targetTitle) == 0)
	{
		// Bring the window to the foreground
		SetForegroundWindow(hwnd);

		// Send space key
		PostMessage(hwnd, WM_KEYDOWN, VK_SPACE, 0);
		Sleep(5);
		PostMessage(hwnd, WM_KEYUP, VK_SPACE, 0);

		data->foundWindow = true;
	}

	return TRUE; // Continue enumeration
}

// Function to send space key to all matching windows until all are closed
void sendSpaceKeyToAllWindows(const wchar_t* windowTitle)
{
	while (true)
	{
		EnumData data;
		data.targetTitle = windowTitle;
		data.foundWindow = false;

		// Enumerate all top-level windows
		EnumWindows(EnumWindowsProc, reinterpret_cast<LPARAM>(&data));

		if (!data.foundWindow)
		{
			// No more windows found, exit loop
			break;
		}

		// Sleep for a short time before the next enumeration
		std::this_thread::sleep_for(std::chrono::milliseconds(100));
	}
}

int main()
{
	const wchar_t* targetTitle = L"libigl viewer";

	std::wcout << L"Sending space key to all windows with title: " << targetTitle << std::endl;
	sendSpaceKeyToAllWindows(targetTitle);

	return 0;
}
