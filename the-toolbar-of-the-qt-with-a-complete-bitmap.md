```cpp
// 加载位图C:\\Users\\Administrator\\Desktop\\ToolWnd.bmp"

#include <QtWidgets>

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    QMainWindow mainWindow;
    QToolBar *toolBar = new QToolBar(&mainWindow);

    // 加载整体位图
    QPixmap fullImage("C:\\Users\\Administrator\\Desktop\\ToolWnd.bmp");

    // 定义图标大小和个数
    QSize iconSize(16, 16); // 设置所需的图标大小
    int iconCount = 6; // 设置图标个数

    // 计算单个图标的大小
    int iconWidth = fullImage.width() / iconCount;
    int iconHeight = fullImage.height();

    for (int i = 0; i < iconCount; ++i) {
        // 切割位图
        QPixmap iconPixmap = fullImage.copy(i * iconWidth, 0, iconWidth, iconHeight);

        // 创建图标并设置为工具栏按钮的图标
        QIcon icon(iconPixmap);

        // 创建工具栏按钮
        QToolButton *toolButton = new QToolButton();
        toolButton->setIcon(icon);

        // 设置按钮样式
        toolButton->setToolButtonStyle(Qt::ToolButtonIconOnly);

        // 将按钮添加到工具栏
        toolBar->addWidget(toolButton);
        QObject::connect(toolButton, &QToolButton::clicked, [i]() {
                  qDebug() << "Button" << i+1 << "clicked!";
              });
    }

    // 将工具栏添加到主窗口
    mainWindow.addToolBar(toolBar);

    mainWindow.show();

    return app.exec();
}

```