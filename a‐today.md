```cpp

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
	int testno;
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
#if 0//this for test 
	viewer.core().camera_eye= Eigen::Vector3f(x,y,z);
#endif
	viewer.core().camera_eye = Eigen::Vector3f(2.02915, 2.34432, 1);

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
void write_to_csv(const std::string& filename, const int num, int grid_size, int time_steps, double isolevel,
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



	std::ofstream file;
	file.open(filename, std::ios::app); // Append mode

	std::stringstream ss;
	ss << num << "," << grid_size << "," << time_steps << "," << isolevel << "," << distance << "," << elapsed << ","
		<< original_faces << "," << swept_faces << "," << " " << " ,"
		<< "\"=HYPERLINK(\"\"" << absolute_screenshot_filename << "\"\", \"\"Screenshot 1\"\")\","
		<< "\"=HYPERLINK(\"\"" << absolute_screenshot_filename2 << "\"\", \"\"Screenshot 2\"\")\","
		<< "\"=HYPERLINK(\"\"" << absolute_obj_filename << "\"\", \"\"model\"\")\","
		<< "\"=HYPERLINK(\"\"" << absolute_screenshot_filename3 << "\"\", \"\"Screenshot 3\"\")\"" << "\n";

	file << ss.str();
	file.close();
}

void check_create_csv(const std::string& filename) {
	std::ifstream file(filename);
	bool file_exists = file.good();
	file.close();

	if (!file_exists) {
		std::ofstream new_file(filename);
		if (new_file.is_open()) {
			// 写入 CSV 表头
			new_file << "testnum, grid_size, time_steps, isolevel, distance, elapsed, F_rows, SF_rows, picture1, picture2, obj_filename, picture3\n";
			new_file.close();
			std::cout << "Created new CSV file: " << filename << std::endl;
		}
		else {
			std::cerr << "Failed to create CSV file: " << filename << std::endl;
		}
	}
	else {
		std::cout << "CSV file already exists: " << filename << std::endl;
	}
}


int main(int argc, char* argv[])
{
	using namespace igl;
	Eigen::MatrixXi F, SF;
	Eigen::MatrixXd V, SV, VT;
	Eigen::MatrixXi SF2;
	Eigen::MatrixXd SV2;


	// 调用函数检查并创建 CSV 文件
	bool show_swept_volume = false;
	// Define a rigid motion
	create_test_directory();
	float distance = 0.0;
	check_create_csv("./test/result.csv");

	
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

	int testnum=0;
	if(argc==6)
	{
		params.testno = atoi(argv[1]);
		cout << "-------------------------------";
	
		params.grid_size = atoi(argv[2]);
		params.time_steps = atoi(argv[3]);
		params.isolevel = atof(argv[4]);
		distance = atof(argv[5]);
		grid_size = params.grid_size;
		time_steps = params.time_steps;
		isolevel = params.isolevel;
		
		const auto transform1 = [argv](const double t)-> Eigen::Affine3d
			{
				Eigen::Affine3d T = Eigen::Affine3d::Identity();
				T.translate(Eigen::Vector3d(0, t * atoi(argv[5]), 0));
				return T;
			};
		

		testnum = params.testno;

		cout << endl;
		cout << endl;
		cout << endl;
		cout << "num:" << testnum<<endl;

		cout << "distance" << argv[5];
		igl::swept_volume(
			V, F, transform1, time_steps, grid_size, isolevel, SV, SF);
	}


	cout << "testnum is:"<<testnum;
	/*if (argc ==5)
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
	*/
	// 输出参数设置信息
	cout << "Grid size: " << grid_size << endl;
	cout << "Time steps: " << time_steps << endl;
	cout << "Isolevel: " << isolevel << endl;

	cerr << "Computing swept volume...";
	cout << endl;
	cout << endl;
	cout << endl;
	cout << endl;
	cout << endl;

	cout << argc;

	if (argc == 1)
	{
		cout << "++++++++++++++++++++++++";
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
					std::wstring screenshot_filename3 = L"./test/" + convertToWstring(to_string(testnum)+"-"+ generateUUID()) + L".png";
					CaptureScreenshot(screenshot_filename3);
					s3 = convertToString(screenshot_filename3);
					std::string targetFilename = csv_filename;
					/*if (isFileOpen(csv_filename)) {
						targetFilename = createFileCopy(csv_filename);
					}*/
					/*if (argc < 5) {
						write_to_csv(targetFilename, uuid, grid_size, time_steps, isolevel, distance, to_string(elapsed),
							F.rows(), SF.rows(), s1, s2, obj_filename, s3);
					}
					else
					{*/
						
						cout <<"test num is"<< testnum;
						write_to_csv(targetFilename, testnum, grid_size, time_steps, isolevel, distance, to_string(elapsed),
							F.rows(), SF.rows(), s1, s2, obj_filename, s3);
					//}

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
#include <iostream>
#include <thread>
#include <chrono>
#include <windows.h>

// Function to send space key
void sendSpaceKeyToWindow(const wchar_t* windowTitle) {
    while (true) {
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

        // Check if window is still valid (exists)
        if (!IsWindow(hwnd)) {
            std::cout << "Window closed. Exiting loop." << std::endl;
            return;
        }

        // Sleep for a short time before sending next space key
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
}

int main() {
    // Send space key to the window with the title "libigl viewer"
    sendSpaceKeyToWindow(L"libigl viewer");

    return 0;
}


import os
import subprocess
import time
from datetime import datetime
import concurrent.futures

# Function to check if a file exists
def file_exists(filename):
    return os.path.exists(filename)

# Function to read paths from files
def read_paths_from_files(paths1_file, paths2_file):
    with open(paths1_file, 'r') as file:
        exe1 = file.readline().strip()
    with open(paths2_file, 'r') as file:
        exe2 = file.readline().strip()
    return exe1, exe2

# Function to run programs with parameters
def run_programs_with_params(param_file, exe1, exe2):
    with open(param_file, 'r') as file:
        params = file.readlines()

    def run_program(exe, param_list):
        subprocess.run([exe] + param_list)

    with concurrent.futures.ThreadPoolExecutor() as executor:
        for param in params:
            param = param.strip()
            print(f"Running with parameters: {param}")

            # Split the param string into individual arguments
            param_list = param.split()

            # Start the first program with parameters
            future1 = executor.submit(run_program, exe1, param_list)
            time.sleep(30)  # Wait for 30 seconds

            # Start the second program
            future2 = executor.submit(run_program, exe2, [])

            # Wait for both programs to complete
            concurrent.futures.wait([future1, future2])

# Function to rename the folder
def rename_folder(original_folder):
    timestamp = datetime.now().strftime("%Y%m%d%H%M%S")
    new_folder = f"{original_folder}+完成{timestamp}"
    os.rename(original_folder, new_folder)
    print(f"Renamed folder to: {new_folder}")

# Main function to orchestrate the process
def main():
    param_file = 'E:/paramtest.txt'
    paths1_file = 'E:/paths1.txt'
    paths2_file = 'E:/paths2.txt'

    if not file_exists(param_file):
        print(f"{param_file} not found!")
        return

    exe1, exe2 = read_paths_from_files(paths1_file, paths2_file)
    print(f"exe1: {exe1}")
    print(f"exe2: {exe2}")

    run_programs_with_params(param_file, exe1, exe2)

    input("Press Enter to exit...")
    if file_exists("./test"):
        rename_folder("./test")

if __name__ == "__main__":
    main()
1 65 10 0.1 20
2 70 10 0.1 20
3 80 10 0.1 20
4 90 10 0.1 20
5 100 10 0.1 20
6 125 10 0.1 20
7 150 10 0.1 20
8 170 10 0.1 20
9 200 10 0.1 20
10 225 10 0.1 10
11 250 10 0.1 20
12 270 10 0.1 20
13 280 10 .01 20
14 300 10 0.1 20
15 400 10 0.1 20
16 500 10 0.1 20
17 80 1 0.1 50 
18 80 2 0.1 50
19 80 3 0.1 50
20 80 5 0.1 50
21 80 10 0.1 50
22 80 20 0.1 50
23 80 40 0.1 50
24 80 80 0.1 50
25 80 100 0.1 50
26 80 120 0.1 50
27 80 240 0.1 50
28 80 500 0.1 50
29 80 20 0.1 20
30 80 20 0.2 20
31 80 20 0.3 20
32 80 20 0.5 20
33 80 20 0.7 20
34 80 20 1 20
35 80 20 2 20
36 80 20 5 20
37 80 20 10 20
38 80 20 15 20
39 80 20 0.1 20
40 80 20 0.1 20
41 80 20 0.1 0.1
42 80 20 0.1 0.2
43 80 20 0.1 0.3
44 80 20 0.1 0.4
45 80 20 0.1 0.5
46 80 20 0.1 0.7
47 80 20 0.1 0.9
48 80 20 0.1 1
49 80 20 0.1 5
50 80 20 0.1 7
51 80 20 0.1 10
52 80 20 0.1 20
53 80 20 0.1 40
C:\Users\Administrator\source\repos\send_space_key\x64\Release\send_space_key.exe
E:\CppProjects\libigl\build\bin\Release\707_SweptVolume.exe


