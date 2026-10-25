#  Can I get the current in focus App?
 Yes, using the GetForegroundWindow function.
https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getforegroundwindow

#  Can I set current in focus App?
Yes, using the SetForegroundWindow function, but only in certain circumstances. An application can make it so this function does not work on it. This would be a tricky thing to work around.
SetForegroundWindow does not show a minimized window so you would need to call ShowWindow(hwnd, SW_RESTORE) first.
https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setforegroundwindow

#  Can I disable key-binds or interrupt them?

#  Can I read user keyboard input after its gone through or do I need to intercept?

#  Can I pause playing media(Audio/Video)?
Yes, with the System Media Transfer Controls API
