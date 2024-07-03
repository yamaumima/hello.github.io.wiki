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


#include <igl/read_triangle_mesh.h>
#include <igl/material_colors.h>
#include <igl/swept_volume.h>
#include <igl/opengl/glfw/Viewer.h>
#include <Eigen/Core>
#include <iostream>
#include <Windows.h>
#include <chrono>
#include <random>
#include "igl/writeOBJ.h"
#define STB_IMAGE_WRITE_IMPLEMENTATION
#include <corecrt_math_defines.h>
#include "../../build/_deps/stb-src/stb_image_write.h"
#include <gdiplus.h>
#include <string>
#include <sstream>
#include <iomanip>
#include <chrono>
#include <ctime>
#pragma comment(lib, "gdiplus.lib")
#include <codecvt>
#include <sys/stat.h>

#include <errno.h>
#include <direct.h>
#include <thread>
#include <boost/math/constants/constants.hpp>
#include <locale>
#include <codecvt>
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <algorithm>
#include <fstream>
#include <string>
#include <sstream>
#include <filesystem>
#include <GLFW/glfw3.h>
#include <igl/bounding_box.cpp>
//using namespace Gdiplus;
using namespace std;

void write_image(const std::string& filename,
                 const Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic>& R,
                 const Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic>& G,
                 const Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic>& B,
                 const Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic>& A)
{
	// Check if all matrices have the same dimensions
	if (R.rows() != G.rows() || R.rows() != B.rows() || R.rows() != A.rows() ||
		R.cols() != G.cols() || R.cols() != B.cols() || R.cols() != A.cols())
	{
		std::cerr << "Error: All matrices must have the same dimensions!" << std::endl;
		return;
	}

	int width = R.cols();
	int height = R.rows();
	std::vector<unsigned char> image_data(4 * width * height);

	for (int i = 0; i < height; ++i)
	{
		for (int j = 0; j < width; ++j)
		{
			// Adjust the row index to flip the image vertically
			int flipped_i = height - 1 - i;
			image_data[4 * (flipped_i * width + j) + 0] = R(i, j);
			image_data[4 * (flipped_i * width + j) + 1] = G(i, j);
			image_data[4 * (flipped_i * width + j) + 2] = B(i, j);
			image_data[4 * (flipped_i * width + j) + 3] = A(i, j);
		}
	}

	// Write the image data to a PNG file
	if (!stbi_write_png(filename.c_str(), width, height, 4, image_data.data(), width * 4))
	{
		std::cerr << "Error: Failed to write the image!" << std::endl;
	}
}

std::string generateUUID()
{
	auto now = std::chrono::system_clock::now();
	auto now_time_t = std::chrono::system_clock::to_time_t(now);
	auto now_ms = std::chrono::duration_cast<std::chrono::milliseconds>(now.time_since_epoch()) % 1000;

	std::ostringstream oss;
	oss << std::put_time(std::localtime(&now_time_t), "%Y%m%d%H%M%S")
		<< std::setw(3) << std::setfill('0') << now_ms.count();
	return oss.str();
}


struct Parameters
{
	int grid_size;
	int time_steps;
	double isolevel;
};

// Function to write data to a CSV file
void write_to_csv(const std::string& filename, const std::string& uuid, int grid_size, int time_steps, double isolevel,
                  float distance, string elapsed, int original_faces, int swept_faces)
{
	std::ofstream file;
	file.open(filename, std::ios::app); // Append mode
	//file << uuid << "," << grid_size << "," << time_steps << "," << isolevel << "," << distance << "," << elapsed << ","
	//	<< swept_faces << "\n";
	file.close();
}


std::string getCurrentWorkingDir()
{
	char buff[FILENAME_MAX];
	_getcwd(buff, FILENAME_MAX);
	std::string current_working_dir(buff);
	return current_working_dir;
}
//
//void write_to_csv(const std::string& filename, const std::string& uuid, int grid_size, int time_steps, double isolevel,
//                  float distance, const std::string& elapsed, int original_faces, int swept_faces,
//                  const std::string& screenshot_filename, const std::string& screenshot_filename2)
//{
//	// Get the current working directory
//	std::string current_working_dir = getCurrentWorkingDir();
//
//	// Construct absolute paths for the screenshot files
//	std::string absolute_screenshot_filename = current_working_dir + "/" + screenshot_filename;
//	std::string absolute_screenshot_filename2 = current_working_dir + "/" + screenshot_filename2;
//
//	// Replace backslashes with forward slashes for compatibility
//	std::replace(absolute_screenshot_filename.begin(), absolute_screenshot_filename.end(), '\\', '/');
//	std::replace(absolute_screenshot_filename2.begin(), absolute_screenshot_filename2.end(), '\\', '/');
//
//	std::ofstream file;
//	file.open(filename, std::ios::app); // Append mode
//
//	std::stringstream ss;
//	ss << uuid << "," << grid_size << "," << time_steps << "," << isolevel << "," << distance << "," << elapsed << ","
//		<< swept_faces << ",\"=HYPERLINK(\"\"" << absolute_screenshot_filename << "\"\", \"\"Screenshot 1\"\")\","
//		<< "\"=HYPERLINK(\"\"" << absolute_screenshot_filename2 << "\"\", \"\"Screenshot 2\"\")\"" << "\n";
//
//	file << ss.str();
//	file.close();
//}


bool write_image(
	const std::string& filename,
	const Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic>& R,
	const Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic>& G,
	const Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic>& B,
	const Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic>& A,
	const int quality)
{
	// Ensure all matrices have the same dimensions
	assert((R.rows() == G.rows()) && (G.rows() == B.rows()) && (B.rows() == A.rows()));
	assert((R.cols() == G.cols()) && (G.cols() == B.cols()) && (B.cols() == A.cols()));

	int width = R.cols();
	int height = R.rows();
	const int comp = 4; // Number of channels (RGBA)
	std::vector<unsigned char> image_data(width * height * comp, 0); // Image data vector

	for (int i = 0; i < height; ++i)
	{
		for (int j = 0; j < width; ++j)
		{
			// Adjust the row index to flip the image vertically
			image_data[(i * width + j) * comp + 0] = R(i, width - 1 - j);
			image_data[(i * width + j) * comp + 1] = G(i, width - 1 - j);
			image_data[(i * width + j) * comp + 2] = B(i, width - 1 - j);
			image_data[(i * width + j) * comp + 3] = A(i, width - 1 - j);
		}
	}

	// Write the image data to a PNG file
	if (!stbi_write_png(filename.c_str(), width, height, comp, image_data.data(), width * comp))
	{
		std::cerr << "Error: Failed to write the image!" << std::endl;
		return false;
	}

	return true;
}


bool directory_exists(const char* path)
{
	struct stat info;
	if (stat(path, &info) != 0)
	{
		// Directory does not exist or an error occurred
		return false;
	}
	else if (info.st_mode & S_IFDIR)
	{
		// Path exists and is a directory
		return true;
	}
	else
	{
		// Path exists but is not a directory
		return false;
	}
}

void create_test_directory()
{
	const char* dir_name = "test";
	const int PATH_MAX = 100;
	char cwd[PATH_MAX]{};
	if (!directory_exists(dir_name))
	{
#ifdef _WIN32
		if (_mkdir(dir_name) != 0)
		{
			std::cerr << "Error creating directory: " << strerror(errno) << std::endl;
		}
		else
		{
			std::cout << "Directory created successfully." << std::endl;
		}

#else
        if (mkdir(dir_name, 0777) != 0) {
            std::cerr << "Error creating directory: " << strerror(errno) << std::endl;
        }
        else {
            std::cout << "Directory created successfully." << std::endl;
        }
#endif
	}
	else
	{
		std::cout << "Directory already exists." << std::endl;
	}

	if (getcwd(cwd, sizeof(cwd)) != NULL)
	{
		std::cout << "Directory created successfully: " << cwd << "/" << dir_name << std::endl;
	}
	else
	{
		std::cerr << "Error getting current working directory" << std::endl;
	}
}

std::wstring convertToWstring(const std::string& utf8str)
{
	std::wstring_convert<codecvt_utf8_utf16<wchar_t>> converter;
	return converter.from_bytes(utf8str);
}

void SaveBitmapToFile(HBITMAP hBitmap, const std::wstring& filename)
{
	Gdiplus::Bitmap bitmap(hBitmap, nullptr);
	CLSID clsid;
	CLSIDFromString(L"{557CF406-1A04-11D3-9A73-0000F81EF32E}", &clsid); // PNG format
	bitmap.Save(filename.c_str(), &clsid, nullptr);
}

HWND FindLibiglViewerWindow()
{
	HWND hwnd = nullptr;
	while ((hwnd = FindWindowEx(nullptr, hwnd, nullptr, "libigl viewer")) == nullptr)
	{
		// Waiting or polling until the window is found
		std::this_thread::sleep_for(std::chrono::milliseconds(100));
	}
	return hwnd;
}

void CaptureScreenshot(const std::wstring& filename)
{
	HWND hwnd = FindLibiglViewerWindow();
	if (hwnd == nullptr)
	{
		std::wcerr << L"Error: libigl viewer window not found.\n";
		return;
	}

	HDC hdcScreen = GetDC(hwnd);
	HDC hdcMem = CreateCompatibleDC(hdcScreen);

	RECT rc;
	GetClientRect(hwnd, &rc);

	HBITMAP hbmScreen = CreateCompatibleBitmap(hdcScreen, rc.right - rc.left, rc.bottom - rc.top);
	SelectObject(hdcMem, hbmScreen);

	BitBlt(hdcMem, 0, 0, rc.right - rc.left, rc.bottom - rc.top, hdcScreen, 0, 0, SRCCOPY);

	SaveBitmapToFile(hbmScreen, filename);

	DeleteObject(hbmScreen);
	DeleteDC(hdcMem);
	ReleaseDC(hwnd, hdcScreen);
}

Eigen::Vector3f up(0, 0, 1);
Eigen::Vector3f center(0, 0, 0);

void update_camera(igl::opengl::glfw::Viewer& viewer, float d, float angle, float z)
{
	// Calculate camera position for a good front and side view
	float x = d * std::cos(angle);
	float y = d * std::sin(angle);

	// Set camera position
	viewer.core().camera_eye = Eigen::Vector3f(x, y, z);

	// Set camera up direction and normalize it
	//	Eigen::Vector3f up(0, 0, 1);
	viewer.core().camera_up = up.normalized();

	// Set camera center
	//Eigen::Vector3f center(0, 0, 0);
	viewer.core().camera_center = center;

	// Print camera position coordinates
	std::cout << "Camera Position: (" << x << ", " << y << ", " << z << ")" << std::endl;
}

void mouse_move_callback(igl::opengl::glfw::Viewer& viewer, int mouse_x, int mouse_y)
{
	// Example: Output mouse coordinates
	std::cout << "Mouse Position: (" << mouse_x << ", " << mouse_y << ")" << std::endl;

	// Update camera position based on mouse movement (for example)
	float d = 2.0f; // Distance from object
	float angle = M_PI / 6.0f; // Angle for good front and side view
	float z = 1.0f; // Height adjustment

	// Simulate camera movement based on mouse position (example)
	float x = d * std::cos(angle + 0.001f * mouse_x);
	float y = d * std::sin(angle + 0.001f * mouse_y);

	// Update camera
	update_camera(viewer, x, y, z);
}

void mouse_scroll_callback(igl::opengl::glfw::Viewer& viewer, float delta_y)
{
	// Example: Output scroll delta
	std::cout << "Mouse Scroll Delta: " << delta_y << std::endl;

	// Adjust zoom based on scroll delta (for example)
	float d = 2.0f + delta_y * 0.1f; // Adjust distance from object based on scroll delta
	float angle = M_PI / 6.0f; // Angle for good front and side view
	float z = 1.0f; // Height adjustment

	// Calculate camera position
	float x = d * std::cos(angle);
	float y = d * std::sin(angle);

	// Update camera
	update_camera(viewer, x, y, z);
}


std::string convertToString(const std::wstring& wstr)
{
	// Set up a converter from wide string to narrow string
	std::wstring_convert<std::codecvt_utf8<wchar_t>> converter;

	// Convert wide string to narrow string (UTF-8)
	return converter.to_bytes(wstr);
}


// Function to check if a file is open


bool isFileOpen(const std::string& filename)
{
	std::ifstream file(filename);
	return file.is_open();
}

// Function to create a copy of the file with a specific name
std::string createFileCopy(const std::string& filename)
{
	std::string copyFilename = filename;
	size_t pos = copyFilename.rfind(".csv");
	if (pos != std::string::npos)
	{
		copyFilename.replace(pos, 4, "_backup.csv");
	}
	else
	{
		copyFilename += "_backup.csv";
	}
	std::ifstream src(filename, std::ios::binary);
	std::ofstream dst(copyFilename, std::ios::binary);
	dst << src.rdbuf();
	return copyFilename;
}

void write_to_csv(const std::string& filename, const std::string& uuid, int grid_size, int time_steps, double isolevel,
                  float distance, const std::string& elapsed, int original_faces, int swept_faces,
                  const std::string& screenshot_filename, const std::string& screenshot_filename2,
                  const std::string& obj_filename, const std::string& screenshot_filename3)
{
	// Get the current working directory
	
	
	std::string current_working_dir = getCurrentWorkingDir();

	// Construct absolute paths for the screenshot files
	std::string absolute_screenshot_filename = current_working_dir + "/" + screenshot_filename;
	std::string absolute_screenshot_filename2 = current_working_dir + "/" + screenshot_filename2;
	std::string absolute_obj_filename = current_working_dir + "/" + obj_filename;
	std::string absolute_screenshot_filename3 = current_working_dir + "/" + screenshot_filename3;

	// Replace backslashes with forward slashes for compatibility
	std::replace(absolute_screenshot_filename.begin(), absolute_screenshot_filename.end(), '\\', '/');
	std::replace(absolute_screenshot_filename2.begin(), absolute_screenshot_filename2.end(), '\\', '/');
	std::replace(absolute_obj_filename.begin(), absolute_obj_filename.end(), '\\', '/');
	std::replace(absolute_screenshot_filename3.begin(), absolute_screenshot_filename3.end(), '\\', '/');

	// Check if the file is open, if so, create a copy and write to it


	std::ofstream file;
	file.open(filename, std::ios::app); // Append mode

	std::stringstream ss;
	ss << uuid << "," << grid_size << "," << time_steps << "," << isolevel << "," << distance << "," << elapsed << ","
		<< original_faces << "," << swept_faces << "," << " " << " ,"
		<< "\"=HYPERLINK(\"\"" << absolute_screenshot_filename << "\"\", \"\"Screenshot 1\"\")\","
		<< "\"=HYPERLINK(\"\"" << absolute_screenshot_filename2 << "\"\", \"\"Screenshot 2\"\")\","
		<< "\"=HYPERLINK(\"\"" << absolute_obj_filename << "\"\", \"\"model\"\")\","
		<< "\"=HYPERLINK(\"\"" << absolute_screenshot_filename3 << "\"\", \"\"Screenshot 3\"\")\"" << "\n";

	file << ss.str();
	file.close();
}

int main(int argc, char* argv[])
{
	using namespace igl;
	Eigen::MatrixXi F, SF;
	Eigen::MatrixXd V, SV, VT;
	Eigen::MatrixXi SF2;
	Eigen::MatrixXd SV2;

	bool show_swept_volume = false;
	// Define a rigid motion
	create_test_directory();
	float distance = 0.0;
	const auto& transform = [&](const double t)-> Eigen::Affine3d
	{
		Eigen::Affine3d T = Eigen::Affine3d::Identity();

		T.translate(Eigen::Vector3d(0, 10 * t, 0));
		distance = 10.0;
		return T;
	};

	read_triangle_mesh(
		"E:\\73cc.obj", V, F);
	cout << R"(Usage:
    [space]  Toggle between transforming original mesh and swept volume
    )";
	igl::opengl::glfw::Viewer viewer;
	viewer.data().set_mesh(V, F);
	viewer.data().set_face_based(true);
	viewer.core().is_animating = !show_swept_volume;

	Parameters params;
	//given the default data
	int grid_size = 53;
	int time_steps = 40;
	double isolevel = 0.1;


	LARGE_INTEGER start{}, end{}, freq{};
	QueryPerformanceFrequency(&freq);
	QueryPerformanceCounter(&start);

	if (argc == 5)
	{
		params.grid_size = atoi(argv[1]);
		params.time_steps = atoi(argv[2]);
		params.isolevel = atof(argv[3]);

		grid_size = params.grid_size;
		time_steps = params.time_steps;
		isolevel = params.isolevel;

		const auto transform1 = [argv](const double t)-> Eigen::Affine3d
		{
			Eigen::Affine3d T = Eigen::Affine3d::Identity();
			T.translate(Eigen::Vector3d(0, t * atoi(argv[4]), 0));
			return T;
		};

		distance = atof(argv[4]);
		cout << "distance" << argv[4];
		igl::swept_volume(
			V, F, transform1, time_steps, grid_size, isolevel, SV, SF);
	}

	// 输出参数设置信息
	cout << "Grid size: " << grid_size << endl;
	cout << "Time steps: " << time_steps << endl;
	cout << "Isolevel: " << isolevel << endl;

	cerr << "Computing swept volume...";


	if (argc <= 4)
	{
		igl::swept_volume(
			V, F, transform, time_steps, grid_size, isolevel, SV, SF);
	}


	float d = 2.0f; // Adjusted distance from the object
	float angle = M_PI / 6.0f;

	// Calculate camera position for a good front and side view
	float x = d * std::cos(angle);
	float y = d * std::sin(angle);
	float z = 1.0f; // Adjust the height as necessary

	// Set camera position
	viewer.core().camera_eye = Eigen::Vector3f(x, y, z);

	// Set camera up direction and normalize it

	viewer.core().camera_up = up.normalized();

	// Set camera center

	viewer.core().camera_center = center;


	update_camera(viewer, d, angle, z);

	cerr << " finished." << endl;
	cout << "Original mesh triangle count: " << F.rows() << endl;
	cout << "Swept volume triangle count: " << SF.rows() << endl;
	QueryPerformanceCounter(&end);
	double elapsed = (end.QuadPart - start.QuadPart) * 1000.0 / freq.QuadPart;
	cout << elapsed << endl;

	cout << "mesh size is: " << "\t" << SF.rows() << "\t" << F.rows();

	string uuid = to_string(grid_size) + "+" + to_string(time_steps) + "+" + to_string(isolevel) + "+" +
		to_string(distance) + "-" + generateUUID().substr(10, 3);
	string csv_filename = "./test/result.csv";
	write_to_csv(csv_filename, uuid, grid_size, time_steps, isolevel, distance, to_string(elapsed), F.rows(),
	             SF.rows());
	bool do_shortcut = false;
	//viewer.callback_mouse_move = [&](igl::opengl::glfw::Viewer& viewer, int mouse_x, int mouse_y) {
	//	mouse_move_callback(viewer, mouse_x, mouse_y);
	//	return true;
	//	};

	//viewer.callback_mouse_scroll = [&](igl::opengl::glfw::Viewer& v, float delta_y) -> bool {
	//	mouse_scroll_callback(v, delta_y);
	//	return true;
	//	};
	//viewer.callback_mouse_down = mouse_click_callback;

	// Calculate bounding box
	Eigen::RowVector3d min_corner, max_corner;
	igl::bounding_box(V, min_corner, max_corner);

	// Print bounding box information
	std::cout << "Bounding Box:" << std::endl;
	std::cout << "Min Corner: (" << min_corner(0) << ", " << min_corner(1) << ", " << min_corner(2) << ")" << std::endl;
	std::cout << "Max Corner: (" << max_corner(0) << ", " << max_corner(1) << ", " << max_corner(2) << ")" << std::endl;

	// Calculate and print bounding box dimensions
	Eigen::RowVector3d dimensions = max_corner - min_corner;
	std::cout << "Dimensions: (" << dimensions(0) << " x " << dimensions(1) << " x " << dimensions(2) << ")" <<
		std::endl;

	string s1;
	string s2;
	string s3;
	string obj_filename = "./test/" + uuid + "_model.obj";
	viewer.callback_key_down =
		[&](igl::opengl::glfw::Viewer& viewer, unsigned char key, int mod)-> bool
		{
			// Key callback to control camera and reset
			static float i = 0.0f;
			static float j = 0.0f;
			static float k = 0.0f;
			static float l = 1.0f; // Default value for up vector
			static float m = 1.0f; // Default value for up vector
			static float n = 0.0f; // Default value for up vector


			switch (key)
			{
			case 'W': // Move camera closer
				d -= 0.1f;
				break;
			case 'S': // Move camera further
				d += 0.1f;
				break;
			case 'A': // Rotate camera counterclockwise
				angle -= 0.1f;
				break;
			case 'D': // Rotate camera clockwise
				angle += 0.1f;
				break;
			case 'Q': // Lower camera
				z -= 0.1f;
				break;
			case 'E': // Raise camera
				z += 0.1f;
				break;
			case 'R': // Reset camera to original position
				d = 2.0f;
				angle = M_PI / 6.0f;
				z = 1.0f;
				update_camera(viewer, d, angle, z);
				break;
			case 'U': // Change up direction (example)
				up = Eigen::Vector3f(m, n, l); // Change up direction to (m, n, l)
				update_camera(viewer, d, angle, z);
				break;
			case 'C': // Change center point (example)
				i += 0.1f;
				center = Eigen::Vector3f(i, j, k); // Change center point to (i, j, k)
				update_camera(viewer, d, angle, z);
				break;
			case 'L': // Adjust center point in the opposite direction
				i -= 0.1f;
				center = Eigen::Vector3f(i, j, k); // Change center point to (i, j, k)
				update_camera(viewer, d, angle, z);
				break;
			case 'J': // Increase j coordinate
				j += 0.1f;
				center = Eigen::Vector3f(i, j, k); // Change center point to (i, j, k)
				update_camera(viewer, d, angle, z);
				break;
			case 'K': // Decrease j coordinate
				j -= 0.1f;
				center = Eigen::Vector3f(i, j, k); // Change center point to (i, j, k)
				update_camera(viewer, d, angle, z);
				break;
			case 'M': // Increase k coordinate
				k += 0.1f;
				center = Eigen::Vector3f(i, j, k); // Change center point to (i, j, k)
				update_camera(viewer, d, angle, z);
				break;
			case 'N': // Decrease k coordinate
				k -= 0.1f;
				center = Eigen::Vector3f(i, j, k); // Change center point to (i, j, k)
				update_camera(viewer, d, angle, z);
				break;
			case '1': // Increase m coordinate (up vector)
				m += 0.1f;
				up = Eigen::Vector3f(m, n, l); // Change up direction to (m, n, l)
				update_camera(viewer, d, angle, z);
				break;
			case '2': // Decrease m coordinate (up vector)
				m -= 0.1f;
				up = Eigen::Vector3f(m, n, l); // Change up direction to (m, n, l)
				update_camera(viewer, d, angle, z);
				break;
			case '3': // Increase n coordinate (up vector)
				n += 0.1f;
				up = Eigen::Vector3f(m, n, l); // Change up direction to (m, n, l)
				update_camera(viewer, d, angle, z);
				break;
			case '4': // Decrease n coordinate (up vector)
				n -= 0.1f;
				up = Eigen::Vector3f(m, n, l); // Change up direction to (m, n, l)
				update_camera(viewer, d, angle, z);
				break;
			case '5': // Increase l coordinate (up vector)
				l += 0.1f;
				up = Eigen::Vector3f(m, n, l); // Change up direction to (m, n, l)
				update_camera(viewer, d, angle, z);
				break;
			case '6': // Decrease l coordinate (up vector)
				l -= 0.1f;
				up = Eigen::Vector3f(m, n, l); // Change up direction to (m, n, l)
				update_camera(viewer, d, angle, z);
				break;
			}

			// Update camera position, center, and up direction
			update_camera(viewer, d, angle, z);

			// Calculate bounding box
			switch (key)
			{
				cout << mod;
			default:
				return false;
			case ' ':

				show_swept_volume = !show_swept_volume;
				viewer.data().clear();

				Gdiplus::GdiplusStartupInput gdiplusStartupInput;
				ULONG_PTR gdiplusToken;
				GdiplusStartup(&gdiplusToken, &gdiplusStartupInput, NULL);

				if (show_swept_volume)
				{
					viewer.data().set_mesh(SV, SF);
					Eigen::Vector3d ambient = Eigen::Vector3d(SILVER_AMBIENT[0], SILVER_AMBIENT[1], SILVER_AMBIENT[2]);
					Eigen::Vector3d diffuse = Eigen::Vector3d(SILVER_DIFFUSE[0], SILVER_DIFFUSE[1], SILVER_DIFFUSE[2]);
					Eigen::Vector3d specular = Eigen::Vector3d(SILVER_SPECULAR[0], SILVER_SPECULAR[1],
					                                           SILVER_SPECULAR[2]);
					viewer.data().uniform_colors(ambient, diffuse, specular);
					do_shortcut = true;
				}
				else
				{
					viewer.data().set_mesh(V, F);
					// Screenshot using Win32 API
					std::wstring screenshot_filename3 = L"./test/" + convertToWstring(generateUUID()) + L".png";
					CaptureScreenshot(screenshot_filename3);
					s3 = convertToString(screenshot_filename3);
					std::string targetFilename = csv_filename;
					/*if (isFileOpen(csv_filename)) {
						targetFilename = createFileCopy(csv_filename);
					}*/
					write_to_csv(targetFilename, uuid, grid_size, time_steps, isolevel, distance, to_string(elapsed),
					             F.rows(), SF.rows(), s1, s2, obj_filename, s3);

					exit(-1);
				}


				string screenshot_filename = "./test/" + uuid + "_screenshot.png";
				string screenshot_filename2 = "./test/" + uuid + "_screenshot2.png";

				s1 = screenshot_filename;
				s2 = screenshot_filename2;

				Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic> R(1280, 800);
				Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic> G(1280, 800);
				Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic> B(1280, 800);
				Eigen::Matrix<unsigned char, Eigen::Dynamic, Eigen::Dynamic> A(1280, 800);
				viewer.core().draw_buffer(viewer.data(), false
				                          , R, G, B, A);
			
				write_image(screenshot_filename, R, G, B, A);

				if (!write_image(screenshot_filename2, R, G, B, A, 1000))
				{
					cerr << "Failed to write image!" << std::endl;
				}
			}
			return true;
		};


	writeOBJ(obj_filename, SV, SF);


	viewer.resize(1280, 800);
	viewer.launch();
}
@echo off
setlocal

REM Check if param.txt exists
if not exist param.txt (
    echo param.txt not found!
    exit /b 1

)

REM Read paths from paths.txt and paths2.txt
set /p exe1=<paths1.txt
set /p exe2=<paths2.txt

REM Output variable contents (for debugging)
echo exe1: %exe1%
echo exe2: %exe2%

REM Loop through each line in param.txt
for /f "tokens=*" %%P in (param.txt) do (
    echo Running with parameters: %%P

    REM Start the first program with parameters
    start "" /B "%exe1%" %%P
    timeout /t 30

    REM Start the second program
    start "" /B "%exe2%"

)

REM Pause to keep the command window open after the loop completes
pause > nul

REM Clear screen
cls

REM Exit batch script
exit /b 0
