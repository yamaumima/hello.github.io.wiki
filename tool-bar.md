```cpp


	// TODO: 在此添加额外的初始化代码
	m_Imagelist.Create(32, 32, ILC_COLOR24 | ILC_MASK, 1, 1);
	m_Imagelist.Add(AfxGetApp()->LoadIcon(IDI_ICON_login));
	m_Imagelist.Add(AfxGetApp()->LoadIcon(IDI_ICON_open));
	m_Imagelist.Add(AfxGetApp()->LoadIcon(IDI_ICON_add));
	m_Imagelist.Add(AfxGetApp()->LoadIcon(IDI_ICON_pay));
	m_Imagelist.Add(AfxGetApp()->LoadIcon(IDI_ICON_rishouru));
	m_Imagelist.Add(AfxGetApp()->LoadIcon(IDI_ICON_reg));
	m_Imagelist.Add(AfxGetApp()->LoadIcon(IDI_ICON_cancel));
	UINT Array[7];

	m_Toolbar.Create(this);
	m_Toolbar.LoadToolBar(IDR_TOOLBAR1);//装载工具栏资源
	//m_Toolbar.SetButtons(Array, 7);
	m_Toolbar.SetButtonText(0, _T("系统登录"));
	m_Toolbar.SetButtonText(1, _T("开台"));
	m_Toolbar.SetButtonText(2, _T("加减菜"));
	m_Toolbar.SetButtonText(3, _T("顾客买单"));
	m_Toolbar.SetButtonText(4, _T("本日收入"));
	m_Toolbar.SetButtonText(5, _T("员工注册"));
	m_Toolbar.SetButtonText(6, _T("退出系统"));
	m_Toolbar.GetToolBarCtrl().SetButtonWidth(60, 120);
	m_Toolbar.GetToolBarCtrl().SetImageList(&m_Imagelist);
	m_Toolbar.SetSizes(CSize(70, 70), CSize(28, 40));

```
![image](https://github.com/yamaumima/hello.github.io/assets/126151105/edd2a427-7c30-4d0c-b2e0-674b1446ab63)
![image](https://github.com/yamaumima/hello.github.io/assets/126151105/e891b822-e39c-427b-86f9-56dda6f126bd)
![image](https://github.com/yamaumima/hello.github.io/assets/126151105/2a14a6d1-ac39-4f06-ac91-9a67d0be06b9)
![image](https://github.com/yamaumima/hello.github.io/assets/126151105/4734f880-6941-4bf6-b658-bcf7d21fe1f6)

