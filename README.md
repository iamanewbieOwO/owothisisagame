# owothisisagame
hi this is my first project and I am a high school student please give me some advice…OvO
import tkinter as tk
from tkinter import messagebox
import random
import time

# ========== 不同好感度的语气 ==========
语气_生气 = ["哼", "唉", "不想说"]
语气_正常 = ["嗯", "好的", "是吗", "这样啊", "哈哈", "不错"]
语气_喜欢 = ["真好", "你也是", "好呀"]
语气_爱恋 = ["想你", "真好", "在一起", "安心"]

# ========== 对话内容 ==========
对话库 = [
    (0, 30, ["哼！", "唉...", "不理你了", "我生气了", "不想说话"]),
    (30, 80, ["今天天气真好", "你喜欢小猫吗？", "我超级爱吃甜食！", "最近在看什么剧？", "你平时喜欢做什么？"]),
    (80, 150, ["和你聊天很开心", "你真好", "嘿嘿", "想多了解你", "你是个温柔的人"]),
    (150, 9999, ["能认识你真好", "今天也好想你", "和你在一起很安心", "你是我最重要的人"]),
]

# ========== 游戏主类 ==========
class 好感度游戏:
    def __init__(self, 窗口):
        self.窗口 = window
        self.窗口.title("好感度游戏")
        self.窗口.geometry("500x600")
        self.窗口.configure(bg="#f0f0f0")
        
        self.玩家名字 = None
        self.好感度 = 50.0
        self.金币 = 100
        self.体力 = 100
        self.天数 = 1
        self.回答问题计数 = 0
        self.当前时间 = "早上"  # 早上/中午/下午/晚上
        
        self.显示名字界面()
    
    def 逐渐黑屏(self, 持续时间=4, 回调函数=None):
        """逐渐黑屏特效"""
        黑屏层 = tk.Toplevel(self.窗口)
        黑屏层.attributes('-alpha', 0)
        黑屏层.attributes('-fullscreen', True)
        黑屏层.configure(bg='black')
        黑屏层.attributes('-topmost', True)
        
        def 增加透明度(当前=0):
            if 当前 < 1.0:
                黑屏层.attributes('-alpha', 当前)
                黑屏层.after(50, lambda: 增加透明度(当前 + 0.05))
            else:
                self.窗口.after(持续时间 * 1000, lambda: 渐显(1.0))
        
        def 渐显(当前):
            if 当前 > 0:
                黑屏层.attributes('-alpha', 当前)
                黑屏层.after(50, lambda: 渐显(当前 - 0.05))
            else:
                黑屏层.destroy()
                if 回调函数:
                    回调函数()
        
        增加透明度(0)
    
    def 检查体力(self):
        """检查体力是否过低"""
        if self.体力 <= 0:
            self.体力 = 0
            self.显示消息("你好像有点累...", "orange")
            self.窗口.after(500, self.体力耗尽弹窗)
            return False
        return True
    
    def 体力耗尽弹窗(self):
        """体力耗尽时的弹窗"""
        弹窗 = tk.Toplevel(self.窗口)
        弹窗.title("⚠️ 体力不足")
        弹窗.geometry("350x200")
        弹窗.configure(bg="#ffffff")
        弹窗.transient(self.窗口)
        弹窗.grab_set()
        
        tk.Label(弹窗, text="你好像有点累...", 
                font=("微软雅黑", 14), bg="#ffffff", fg="#e74c3c").pack(pady=20)
        tk.Label(弹窗, text="去休息一会吧。", 
                font=("微软雅黑", 12), bg="#ffffff").pack(pady=10)
        
        def 休息():
            弹窗.destroy()
            self.逐渐黑屏(5, self.休息醒来)
        
        tk.Button(弹窗, text="YES", font=("微软雅黑", 12),
                 bg="#3498db", fg="white", width=15,
                 command=休息).pack(pady=20)
    
    def 休息醒来(self):
        """休息醒来，天数+2，体力恢复"""
        self.天数 += 2
        self.体力 = 100
        self.好感度 += random.uniform(3, 6)
        self.更新时间显示()
        self.显示消息(f"你休息了两天...\n醒来时已经是第{self.天数}天了\n体力恢复了，好感度 +{random.uniform(3, 6):.1f}", "green")
        self.返回选项界面()
    
    def 获取随机对话(self):
        for 最低, 最高, 对话列表 in 对话库:
            if 最低 <= self.好感度 <= 最高:
                return random.choice(对话列表)
        return random.choice(语气_正常)
    
    def 更新时间显示(self):
        self.好感度标签.config(text=f"❤️ {self.好感度:.1f}")
        self.金币标签.config(text=f"💰 {self.金币}")
        self.体力标签.config(text=f"⚡ {self.体力}")
        self.天数标签.config(text=f"📅 第{self.天数}天")
        self.时间标签.config(text=f"🕐 {self.当前时间}")
    
    # ========== 名字输入界面 ==========
    def 显示名字界面(self):
        for widget in self.窗口.winfo_children():
            widget.destroy()
        
        输入框架 = tk.Frame(self.窗口, bg="#ffffff", bd=2, relief="ridge")
        输入框架.place(relx=0.5, rely=0.5, anchor="center", width=400, height=250)
        
        tk.Label(输入框架, text="🌸 好感度游戏 🌸", 
                font=("微软雅黑", 18, "bold"), bg="#ffffff", fg="#e74c3c").pack(pady=20)
        
        tk.Label(输入框架, text="请输入你的名字：", 
                font=("微软雅黑", 14), bg="#ffffff").pack(pady=10)
        
        self.名字输入框 = tk.Entry(输入框架, font=("微软雅黑", 14), width=20, justify="center")
        self.名字输入框.pack(pady=10)
        self.名字输入框.focus()
        
        tk.Button(输入框架, text="开始游戏", font=("微软雅黑", 12),
                 bg="#3498db", fg="white", width=15,
                 command=self.确认名字).pack(pady=20)
        
        self.名字输入框.bind("<Return>", lambda event: self.确认名字())
    
    def 确认名字(self):
        名字 = self.名字输入框.get().strip()
        if 名字 == "":
            messagebox.showwarning("提示", "请输入你的名字~")
            return
        
        self.玩家名字 = 名字
        for widget in self.窗口.winfo_children():
            widget.destroy()
        self.创建游戏界面()
        self.显示对话()
    
    # ========== 游戏主界面 ==========
    def 创建游戏界面(self):
        self.窗口.configure(bg="#f0f0f0")
        
        # 顶部信息栏
        信息栏 = tk.Frame(self.窗口, bg="#f0f0f0")
        信息栏.pack(fill="x", pady=5)
        
        self.好感度标签 = tk.Label(信息栏, text=f"❤️ {self.好感度:.1f}", 
                                 font=("微软雅黑", 11), bg="#f0f0f0", fg="#e74c3c")
        self.好感度标签.pack(side="left", padx=10)
        
        self.金币标签 = tk.Label(信息栏, text=f"💰 {self.金币}", 
                               font=("微软雅黑", 11), bg="#f0f0f0", fg="#f39c12")
        self.金币标签.pack(side="left", padx=10)
        
        self.体力标签 = tk.Label(信息栏, text=f"⚡ {self.体力}", 
                               font=("微软雅黑", 11), bg="#f0f0f0", fg="#2ecc71")
        self.体力标签.pack(side="left", padx=10)
        
        self.天数标签 = tk.Label(信息栏, text=f"📅 第{self.天数}天", 
                               font=("微软雅黑", 11), bg="#f0f0f0", fg="#3498db")
        self.天数标签.pack(side="left", padx=10)
        
        self.时间标签 = tk.Label(信息栏, text=f"🕐 {self.当前时间}", 
                               font=("微软雅黑", 11), bg="#f0f0f0", fg="#9b59b6")
        self.时间标签.pack(side="left", padx=10)
        
        # 对话区域
        self.对话框架 = tk.Frame(self.窗口, bg="#ffffff", relief="ridge", bd=2)
        self.对话框架.pack(fill="both", expand=True, padx=20, pady=10)
        
        self.对话标签 = tk.Label(self.对话框架, text="", font=("微软雅黑", 14), 
                                bg="#ffffff", fg="#333", wraplength=400, justify="center")
        self.对话标签.pack(expand=True, padx=20, pady=30)
        
        self.继续按钮 = tk.Button(self.窗口, text="▶ 继续", font=("微软雅黑", 12),
                                 bg="#3498db", fg="white", width=15,
                                 command=self.下一句对话)
        self.继续按钮.pack(pady=10)
        
        self.当前对话列表 = []
        self.当前对话索引 = 0
    
    def 更新时间(self):
        """根据回答问题次数更新时间"""
        if self.回答问题计数 >= 19:
            self.当前时间 = "晚上"
        elif self.回答问题计数 >= 10:
            self.当前时间 = "下午"
        elif self.回答问题计数 >= 5:
            self.当前时间 = "中午"
        else:
            self.当前时间 = "早上"
        self.时间标签.config(text=f"🕐 {self.当前时间}")
        
        # 晚上19题后触发睡觉选择
        if self.回答问题计数 >= 19 and not hasattr(self, '已触发睡觉'):
            self.已触发睡觉 = True
            self.触发睡觉选择()
    
    def 触发睡觉选择(self):
        """晚上触发睡觉选择"""
        for widget in self.对话框架.winfo_children():
            widget.destroy()
        
        self.继续按钮.pack_forget()
        
        tk.Label(self.对话框架, text="🌙 现在已经是晚上了", 
                font=("微软雅黑", 16), bg="#ffffff").pack(pady=30)
        tk.Label(self.对话框架, text="要睡觉吗？", 
                font=("微软雅黑", 14), bg="#ffffff").pack(pady=10)
        
        按钮框架 = tk.Frame(self.对话框架, bg="#ffffff")
        按钮框架.pack(pady=20)
        
        tk.Button(按钮框架, text="😴 睡觉", font=("微软雅黑", 12),
                 bg="#2ecc71", fg="white", width=12,
                 command=self.睡觉).pack(side="left", padx=10)
        
        tk.Button(按钮框架, text="🌙 熬夜吧", font=("微软雅黑", 12),
                 bg="#e74c3c", fg="white", width=12,
                 command=self.熬夜).pack(side="left", padx=10)
    
    def 睡觉(self):
        """选择睡觉"""
        self.逐渐黑屏(4, self.睡醒)
    
    def 睡醒(self):
        self.天数 += 1
        self.体力 = 100
        self.好感度 += random.uniform(2, 5)
        self.回答问题计数 = 0
        self.当前时间 = "早上"
        self.更新时间显示()
        self.显示消息(f"新的一天！第{self.天数}天\n体力恢复了，好感度 +{random.uniform(2, 5):.1f}", "green")
        self.返回选项界面()
    
    def 熬夜(self):
        """选择熬夜，弹出子选项"""
        for widget in self.对话框架.winfo_children():
            widget.destroy()
        
        tk.Label(self.对话框架, text="熬夜做什么？", 
                font=("微软雅黑", 16), bg="#ffffff").pack(pady=30)
        
        按钮框架 = tk.Frame(self.对话框架, bg="#ffffff")
        按钮框架.pack(pady=10)
        
        tk.Button(按钮框架, text="💼 工作", font=("微软雅黑", 11),
                 bg="#e67e22", fg="white", width=10,
                 command=self.熬夜工作).pack(pady=5)
        tk.Button(按钮框架, text="🍺 喝酒", font=("微软雅黑", 11),
                 bg="#9b59b6", fg="white", width=10,
                 command=self.熬夜喝酒).pack(pady=5)
        tk.Button(按钮框架, text="📱 玩手机", font=("微软雅黑", 11),
                 bg="#3498db", fg="white", width=10,
                 command=self.熬夜玩手机).pack(pady=5)
        tk.Button(按钮框架, text="😴 还是睡觉吧", font=("微软雅黑", 11),
                 bg="#2ecc71", fg="white", width=10,
                 command=self.睡觉).pack(pady=5)
    
    def 熬夜工作(self):
        """熬夜工作，赚500-600，体力-20"""
        收入 = random.randint(500, 600)
        self.金币 += 收入
        self.体力 -= 20
        self.更新时间显示()
        self.显示消息(f"你熬夜工作赚了{收入}金币！\n体力 -20", "orange")
        
        if not self.检查体力():
            return
        
        self.逐渐黑屏(5, self.熬夜醒来)
    
    def 熬夜喝酒(self):
        """熬夜喝酒，体力-15，好感度随机变化"""
        变化 = random.uniform(-8, -3)
        self.好感度 += 变化
        self.体力 -= 15
        self.更新时间显示()
        self.显示消息(f"你喝了点酒...\n好感度 {变化:.1f}，体力 -15", "orange")
        
        if not self.检查体力():
            return
        
        self.逐渐黑屏(5, self.熬夜醒来)
    
    def 熬夜玩手机(self):
        """熬夜玩手机，体力-10"""
        self.体力 -= 10
        self.更新时间显示()
        self.显示消息(f"你玩了一晚上手机...\n体力 -10", "orange")
        
        if not self.检查体力():
            return
        
        self.逐渐黑屏(5, self.熬夜醒来)
    
    def 熬夜醒来(self):
        """熬夜后醒来"""
        self.天数 += 1
        self.体力 = max(0, self.体力)
        self.回答问题计数 = 0
        self.当前时间 = "早上"
        self.更新时间显示()
        self.显示消息(f"天亮了...第{self.天数}天\n你感觉很疲惫", "orange")
        
        if self.体力 <= 0:
            self.检查体力()
        else:
            self.返回选项界面()
    
    # ========== 对话系统 ==========
    def 显示对话(self):
        self.当前对话列表 = []
        for _ in range(3):
            self.当前对话列表.append(self.获取随机对话())
        self.当前对话索引 = 0
        self.显示当前对话()
    
    def 显示当前对话(self):
        if self.当前对话索引 < len(self.当前对话列表):
            self.对话标签.config(text=f"「{self.当前对话列表[self.当前对话索引]}」")
        else:
            self.显示选项界面()
    
    def 下一句对话(self):
        self.当前对话索引 += 1
        if self.当前对话索引 < len(self.当前对话列表):
            self.显示当前对话()
        else:
            self.显示选项界面()
    
    # ========== 选项界面 ==========
    def 显示选项界面(self):
        self.继续按钮.pack_forget()
        
        for widget in self.对话框架.winfo_children():
            widget.destroy()
        
        tk.Label(self.对话框架, text="你想做什么？", 
                font=("微软雅黑", 16, "bold"), bg="#ffffff").pack(pady=20)
        
        选项框架 = tk.Frame(self.对话框架, bg="#ffffff")
        选项框架.pack(pady=20)
        
        选项列表 = [
            ("💬 聊天", self.聊天),
            ("🛒 商店", self.商店),
            ("🤝 互动", self.互动),
            ("💼 工作", self.工作),
        ]
        
        for 文字, 命令 in 选项列表:
            btn = tk.Button(选项框架, text=文字, font=("微软雅黑", 12),
                           bg="#3498db", fg="white", width=15,
                           command=命令)
            btn.pack(pady=5)
    
    def 返回选项界面(self):
        self.显示对话()
    
    # ========== 聊天 ==========
    def 聊天(self):
        for widget in self.对话框架.winfo_children():
            widget.destroy()
        
        问题库 = [
            ("你最喜欢什么颜色？", ["红色", "蓝色", "绿色"], 1),
            ("周末喜欢做什么？", ["打游戏", "看书", "运动"], 0),
            ("你喜欢什么动物？", ["猫", "狗", "兔子"], 1),
        ]
        
        问题, 选项, 正确索引 = random.choice(问题库)
        
        tk.Label(self.对话框架, text=问题, font=("微软雅黑", 14), 
                bg="#ffffff", wraplength=400).pack(pady=20)
        
        选项框架 = tk.Frame(self.对话框架, bg="#ffffff")
        选项框架.pack(pady=10)
        
        for i, opt in enumerate(选项):
            btn = tk.Button(选项框架, text=opt, font=("微软雅黑", 11),
                           bg="#2ecc71", fg="white", width=10,
                           command=lambda i=i: self.回答问题(i, 正确索引))
            btn.pack(side="left", padx=5)
        
        tk.Button(self.对话框架, text="← 返回", font=("微软雅黑", 10),
                 bg="#95a5a6", fg="white", command=self.返回选项界面).pack(pady=15)
    
    def 回答问题(self, 选择, 正确索引):
        增减 = random.uniform(5, 8) if 选择 == 正确索引 else random.uniform(3, 5)
        
        if 选择 == 正确索引:
            self.好感度 += 增减
            self.显示消息(f"✓ 回答正确！好感度 +{增减:.1f}", "green")
        else:
            self.好感度 -= 增减
            self.显示消息(f"✗ 回答错误... 好感度 -{增减:.1f}", "red")
        
        self.回答问题计数 += 1
        self.更新时间()
        self.更新时间显示()
        self.返回选项界面()
    
    # ========== 商店、互动、工作（简化版）==========
    def 商店(self):
        for widget in self.对话框架.winfo_children():
            widget.destroy()
        
        tk.Label(self.对话框架, text="🛒 商店", font=("微软雅黑", 18, "bold"),
                bg="#ffffff").pack(pady=10)
        
        商品列表 = [("🌹 玫瑰花", 50, 12), ("🍫 巧克力", 80, 15)]
        
        for 名称, 价格, 好感 in 商品列表:
            frame = tk.Frame(self.对话框架, bg="#ffffff")
            frame.pack(fill="x", padx=20, pady=5)
            tk.Label(frame, text=f"{名称}  💰{价格}  ❤️+{好感}", 
                    font=("微软雅黑", 12), bg="#ffffff").pack(side="left")
            tk.Button(frame, text="购买", font=("微软雅黑", 10),
                     bg="#2ecc71", fg="white", width=6,
                     command=lambda p=价格, g=好感: self.购买(p, g)).pack(side="right")
        
        tk.Button(self.对话框架, text="← 返回", command=self.返回选项界面).pack(pady=15)
    
    def 购买(self, 价格, 好感):
        if self.金币 >= 价格:
            self.金币 -= 价格
            self.好感度 += 好感
            self.更新时间显示()
            self.显示消息(f"购买成功！好感度 +{好感}", "green")
        else:
            self.显示消息("金币不足！", "red")
        self.返回选项界面()
    
    def 互动(self):
        for widget in self.对话框架.winfo_children():
            widget.destroy()
        
        tk.Label(self.对话框架, text="🤝 互动", font=("微软雅黑", 18, "bold"),
                bg="#ffffff").pack(pady=10)
        
        互动列表 = [("摸摸头", 8), ("牵手", 10)]
        
        for 文字, 增减 in 互动列表:
            frame = tk.Frame(self.对话框架, bg="#ffffff")
            frame.pack(fill="x", padx=20, pady=5)
            tk.Label(frame, text=f"{文字}  ❤️+{增减}", 
                    font=("微软雅黑", 12), bg="#ffffff").pack(side="left")
            tk.Button(frame, text="互动", font=("微软雅黑", 10),
                     bg="#9b59b6", fg="white", width=6,
                     command=lambda a=增减: self.执行互动(a)).pack(side="right")
        
        tk.Button(self.对话框架, text="← 返回", command=self.返回选项界面).pack(pady=15)
    
    def 执行互动(self, 增减):
        self.好感度 += 增减
        self.更新时间显示()
        self.显示消息(f"互动成功！好感度 +{增减}", "purple")
        self.返回选项界面()
    
    def 工作(self):
        for widget in self.对话框架.winfo_children():
            widget.destroy()
        
        tk.Label(self.对话框架, text="💼 工作", font=("微软雅黑", 18, "bold"),
                bg="#ffffff").pack(pady=10)
        
        工作列表 = [("💻 敲代码", 30), ("📚 家教", 40)]
        
        for 名称, 奖励 in 工作列表:
            frame = tk.Frame(self.对话框架, bg="#ffffff")
            frame.pack(fill="x", padx=20, pady=5)
            tk.Label(frame, text=f"{名称}  💰+{奖励}", 
                    font=("微软雅黑", 12), bg="#ffffff").pack(side="left")
            tk.Button(frame, text="工作", font=("微软雅黑", 10),
                     bg="#e67e22", fg="white", width=6,
                     command=lambda r=奖励: self.执行工作(r)).pack(side="right")
        
        tk.Button(self.对话框架, text="← 返回", command=self.返回选项界面).pack(pady=15)
    
    def 执行工作(self, 奖励):
        self.金币 += 奖励
        self.更新时间显示()
        self.显示消息(f"工作完成！获得{奖励}金币", "orange")
        self.返回选项界面()
    
    def 显示消息(self, 消息, 颜色):
        消息窗口 = tk.Toplevel(self.窗口)
        消息窗口.title("提示")
        消息窗口.geometry("300x100")
        消息窗口.configure(bg="#ffffff")
        tk.Label(消息窗口, text=消息, font=("微软雅黑", 12), 
                bg="#ffffff", fg=颜色).pack(expand=True)
        消息窗口.after(1500, 消息窗口.destroy)

# 运行
if __name__ == "__main__":
    window = tk.Tk()
    game = 好感度游戏(window)
    window.mainloop()
