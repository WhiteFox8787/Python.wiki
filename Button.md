```Python
#第一步, 先导入 tkinter 进来
import tkinter as tk

#第二步, 创建窗口 Window
window = tk.Tk()

#第三步, 给窗口起名
window.title('My Title')

#第四步, 设定窗口大小(长 x 宽)
window.geometry('500x800') #窗口单位是像素

#第五步, 创建一个字符串变量
var = tk.StringVar()

#第六步,创建一个 Lable
l = tk.Label(window, textvariable=var, bg='green', fg='Black', font=('Arial', 12), width=30, height=2)

                                                  #说明： bg是背景颜色, fg是字体颜色, font是字体, width是长, height是高 (注意！这里的高和长是字符的高长)

#第七步, 先定义一个函数,等点击 Button 时调用
Click = False
def Button_Command():
    global Click
    if Click == False:
        Click = True
        var.set('you hit me')
    else:
        Click = False
        var.set('')

#第八部, 在窗口放置 Button 按钮
Btn =tk.Button(window, text = 'Click Me', font=('Arial', 12), width = 10, height = 1, command = Button_Command())
Btn.pack()

#第九步, 主窗口循环显示
window.mainloop()
```