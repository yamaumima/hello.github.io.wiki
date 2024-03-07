Welcome to the hello.github.io wiki!
if(lineIndex==m_LineAddresses.size()-1)
{
    const double T_ELAPSED = (double)(clock() - m_lnStartTimeCodeProcess) / CLOCKS_PER_SEC;


    int hours = (int)T_ELAPSED / 3600; // 计算小时数
    int minutes = ((int)T_ELAPSED % 3600) / 60; // 计算分钟数
    int seconds = ((int)T_ELAPSED % 3600) % 60; // 计算秒数

    CString elapsed_time;
    elapsed_time.Format(_T("加载时间为：%02d个小时，%02d分，%02d秒"), hours, minutes, seconds);
    m_pDlgSimulationResult->AddResult(elapsed_time, CORRECT_TYPE);
}
![045_商店-20](https://github.com/yamaumima/hello.github.io/assets/126151105/f7e29f34-0db9-454f-b57f-5c33c1206842)
