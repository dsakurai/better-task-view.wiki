Requirements
------------

The Task View feature in Windows 11 has some room for improvement.

**Window position:** Original window positions are apparently ignored in the Task View.

**Animation speed:** too fast for the eyes to follow.


References
----------
[Desktop Window Manager](https://learn.microsoft.com/en-us/windows/win32/api/_dwm/)

Writing a custom window manager on Windows using the Desktop Window Manager (DWM) involves a deep understanding of the Windows API, particularly the functions and structures related to window management and DWM. Below is a high-level overview of the steps and considerations for developing a custom window manager:

### Prerequisites
1. **Programming Language**: C++ is commonly used for system-level programming on Windows.
2. **Development Environment**: Visual Studio is recommended for its robust debugging and development tools.
3. **Windows SDK**: Ensure you have the latest Windows SDK installed.

### Key Concepts
1. **Desktop Window Manager (DWM)**: DWM is responsible for the visual effects in Windows (e.g., transparency, 3D window transitions). You will interact with DWM for custom rendering and window manipulation.
2. **Windows API**: Understanding functions such as `CreateWindow`, `ShowWindow`, `MoveWindow`, and message handling through `WndProc` is essential.
3. **Hooks and Callbacks**: You may need to use Windows hooks (e.g., `SetWindowsHookEx`) to intercept and manipulate window messages.

### Steps to Develop a Custom Window Manager

#### 1. Setting Up the Environment
- Install Visual Studio and the Windows SDK.
- Create a new Windows Desktop Application project.

#### 2. Understanding DWM and Window Management
- Familiarize yourself with DWM functions like `DwmExtendFrameIntoClientArea` and `DwmEnableComposition`.
- Study the Windows API for window creation and management.

#### 3. Creating the Main Application Window
- Implement the main message loop and window procedure (`WndProc`).

```cpp
#include <windows.h>

LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam) {
    switch (msg) {
        case WM_DESTROY:
            PostQuitMessage(0);
            break;
        default:
            return DefWindowProc(hwnd, msg, wParam, lParam);
    }
    return 0;
}

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow) {
    WNDCLASSEX wc = { sizeof(WNDCLASSEX), CS_CLASSDC, WndProc, 0L, 0L, GetModuleHandle(NULL), NULL, NULL, NULL, NULL, _T("CustomWM"), NULL };
    RegisterClassEx(&wc);
    HWND hwnd = CreateWindow(wc.lpszClassName, _T("Custom Window Manager"), WS_OVERLAPPEDWINDOW, 100, 100, 800, 600, NULL, NULL, wc.hInstance, NULL);
    ShowWindow(hwnd, nCmdShow);
    UpdateWindow(hwnd);

    MSG msg;
    while (GetMessage(&msg, NULL, 0, 0)) {
        TranslateMessage(&msg);
        DispatchMessage(&msg);
    }
    UnregisterClass(wc.lpszClassName, wc.hInstance);
    return 0;
}
```

#### 4. Implementing Window Management
- Use hooks to intercept window creation and manipulation messages.
- Example of setting a hook:

```cpp
HHOOK hHook = SetWindowsHookEx(WH_CALLWNDPROC, CallWndProc, NULL, GetCurrentThreadId());

LRESULT CALLBACK CallWndProc(int nCode, WPARAM wParam, LPARAM lParam) {
    if (nCode == HC_ACTION) {
        CWPSTRUCT *pwp = (CWPSTRUCT *)lParam;
        // Handle window messages here
    }
    return CallNextHookEx(hHook, nCode, wParam, lParam);
}
```

#### 5. Custom Rendering with DWM
- Extend the frame into the client area for custom rendering.

```cpp
MARGINS margins = { -1 };
DwmExtendFrameIntoClientArea(hwnd, &margins);
```

#### 6. Handling Window Events
- Customize window behavior by handling specific messages in your `WndProc`.

```cpp
case WM_NCHITTEST:
    // Custom hit test to implement window dragging, resizing, etc.
    break;
```

#### 7. Testing and Debugging
- Thoroughly test the custom window manager to ensure stability and performance.
- Use debugging tools in Visual Studio to monitor for any issues.

### Additional Resources
- **Windows API Documentation**: [Microsoft Docs](https://docs.microsoft.com/en-us/windows/win32/api/)
- **DWM API Reference**: [Microsoft Docs on DWM](https://docs.microsoft.com/en-us/windows/win32/dwm/)
- **Sample Code**: Look for open-source projects or sample code to understand implementation details.

### Conclusion
Developing a custom window manager on Windows using DWM is a complex task that requires a solid understanding of Windows internals and the DWM API. By following the steps outlined above and leveraging available resources, you can create a custom window manager tailored to your needs.