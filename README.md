<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI微信 - 集成URL.createObjectURL</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'PingFang SC', 'Helvetica Neue', Arial, sans-serif;
        }
        
        body {
            background-color: #f9f0f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }
        
        .iphone-frame {
            width: 390px;
            height: 844px;
            background: #fff;
            border-radius: 40px;
            overflow: hidden;
            box-shadow: 0 0 50px rgba(0, 0, 0, 0.1);
            display: flex;
            flex-direction: column;
            position: relative;
            border: 10px solid #1a1a1a;
        }
        
        .status-bar {
            height: 44px;
            background: linear-gradient(to right, #ff9bc9, #ff7bac);
            color: white;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
            font-size: 14px;
        }
        
        .app-container {
            flex: 1;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }
        
        /* 顶部导航 */
        .header {
            height: 50px;
            background: linear-gradient(to right, #ff9bc9, #ff7bac);
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 15px;
            color: white;
        }
        
        /* 内容区域 */
        .content {
            flex: 1;
            overflow: hidden;
            position: relative;
        }
        
        .page {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow-y: auto;
            padding: 10px;
            display: none;
            background: #f5f5f5;
        }
        
        .page.active {
            display: block;
        }
        
        /* 底部导航 */
        .tab-bar {
            height: 60px;
            background: #f9f0f5;
            display: flex;
            justify-content: space-around;
            align-items: center;
            border-top: 1px solid #eee;
        }
        
        .tab {
            display: flex;
            flex-direction: column;
            align-items: center;
            color: #888;
            font-size: 12px;
        }
        
        .tab.active {
            color: #ff7bac;
        }
        
        .tab i {
            font-size: 24px;
            margin-bottom: 4px;
        }
        
        /* 聊天界面样式 */
        .chat-list {
            padding: 10px;
        }
        
        .chat-item {
            display: flex;
            padding: 12px;
            border-bottom: 1px solid #eee;
        }
        
        .chat-avatar {
            width: 50px;
            height: 50px;
            border-radius: 8px;
            background: #ffc2dd;
            margin-right: 12px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-size: 20px;
            overflow: hidden;
        }
        
        .chat-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .chat-info {
            flex: 1;
        }
        
        .chat-name {
            font-weight: 500;
            margin-bottom: 5px;
        }
        
        .chat-preview {
            font-size: 14px;
            color: #888;
        }
        
        /* 聊天对话框 */
        .chat-container {
            display: flex;
            flex-direction: column;
            height: 100%;
        }
        
        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 15px;
            background: #f0f0f0;
        }
        
        .message {
            max-width: 70%;
            margin-bottom: 15px;
            display: flex;
        }
        
        .message.self {
            align-self: flex-end;
            margin-left: auto;
            flex-direction: row-reverse;
        }
        
        .message-avatar {
            width: 40px;
            height: 40px;
            border-radius: 5px;
            background: #ffc2dd;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            margin: 0 8px;
            overflow: hidden;
        }
        
        .message-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .message-content {
            background: white;
            padding: 10px 15px;
            border-radius: 8px;
            box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
        }
        
        .message.self .message-content {
            background: #95ec69;
        }
        
        .chat-input {
            height: 50px;
            border-top: 1px solid #eee;
            display: flex;
            align-items: center;
            padding: 0 10px;
            background: white;
        }
        
        .chat-input input {
            flex: 1;
            border: none;
            padding: 10px;
            outline: none;
        }
        
        .chat-input button {
            background: #ff7bac;
            color: white;
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            margin-left: 10px;
            cursor: pointer;
        }
        
        /* 朋友圈样式 */
        .moments-header {
            height: 200px;
            position: relative;
            margin-bottom: 60px;
        }
        
        .moments-bg {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .moments-user {
            position: absolute;
            bottom: -50px;
            left: 20px;
            display: flex;
            align-items: flex-end;
        }
        
        .moments-avatar {
            width: 100px;
            height: 100px;
            border-radius: 10px;
            border: 3px solid white;
            background: #ffc2dd;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-size: 40px;
            overflow: hidden;
        }
        
        .moments-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .moments-name {
            margin-left: 10px;
            color: white;
            font-weight: 500;
            text-shadow: 0 0 5px rgba(0, 0, 0, 0.5);
            margin-bottom: 15px;
        }
        
        .moments-list {
            padding: 10px;
        }
        
        .moment {
            padding: 15px;
            border-bottom: 1px solid #eee;
        }
        
        .moment-user {
            display: flex;
            align-items: center;
            margin-bottom: 10px;
        }
        
        .moment-avatar {
            width: 40px;
            height: 40px;
            border-radius: 5px;
            background: #ffc2dd;
            margin-right: 10px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            overflow: hidden;
        }
        
        .moment-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .moment-content {
            margin: 10px 0;
        }
        
        .moment-img {
            width: 100%;
            border-radius: 5px;
            margin: 10px 0;
            max-height: 200px;
            object-fit: cover;
        }
        
        .moment-actions {
            display: flex;
            justify-content: space-between;
            color: #888;
            font-size: 14px;
        }
        
        /* 角色设定样式 */
        .settings-container {
            padding: 15px;
        }
        
        .setting-section {
            background: white;
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 15px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
        }
        
        .setting-title {
            font-weight: 500;
            margin-bottom: 15px;
            color: #ff7bac;
        }
        
        .avatar-upload {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .avatar-preview {
            width: 80px;
            height: 80px;
            border-radius: 10px;
            background: #ffc2dd;
            margin-right: 15px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-size: 30px;
            overflow: hidden;
            position: relative;
        }
        
        .avatar-preview img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .upload-btn {
            background: #ff7bac;
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            border: none;
            cursor: pointer;
        }
        
        .input-group {
            margin-bottom: 15px;
        }
        
        .input-group label {
            display: block;
            margin-bottom: 5px;
            color: #666;
        }
        
        .input-group input, .input-group textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            outline: none;
        }
        
        .input-group textarea {
            height: 100px;
            resize: vertical;
        }
        
        .save-btn {
            background: #ff7bac;
            color: white;
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
            margin-top: 10px;
        }
        
        /* 模态框样式 */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }
        
        .modal-content {
            background: white;
            width: 80%;
            max-width: 400px;
            border-radius: 15px;
            padding: 20px;
        }
        
        .modal-title {
            font-weight: 500;
            margin-bottom: 15px;
            text-align: center;
            color: #ff7bac;
        }
        
        .modal-buttons {
            display: flex;
            justify-content: space-between;
            margin-top: 20px;
        }
        
        .modal-btn {
            padding: 8px 20px;
            border-radius: 20px;
            border: none;
            cursor: pointer;
        }
        
        .modal-btn.primary {
            background: #ff7bac;
            color: white;
        }
        
        .modal-btn.secondary {
            background: #eee;
            color: #666;
        }
        
        /* 隐藏的文件输入 */
        .hidden-file-input {
            display: none;
        }
        
        /* 上传提示 */
        .upload-tip {
            font-size: 12px;
            color: #888;
            margin-top: 5px;
        }
    </style>
</head>
<body>
    <div class="iphone-frame">
        <div class="status-bar">
            <span>9:41</span>
            <span>AI微信</span>
            <span><i class="fas fa-battery-full"></i></span>
        </div>
        
        <div class="app-container">
            <div class="header">
                <span>微信</span>
                <div>
                    <i class="fas fa-search"></i>
                    <i class="fas fa-plus" id="showSettings"></i>
                </div>
            </div>
            
            <div class="content">
                <!-- 聊天列表页 -->
                <div class="page active" id="chats-page">
                    <div class="chat-list">
                        <div class="chat-item">
                            <div class="chat-avatar">
                                <img src="https://images.unsplash.com/photo-1589254065878-42c9da997008?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="小爱同学">
                            </div>
                            <div class="chat-info">
                                <div class="chat-name">小爱同学</div>
                                <div class="chat-preview">你好呀！今天有什么想聊的吗？</div>
                            </div>
                        </div>
                        
                        <div class="chat-item">
                            <div class="chat-avatar">
                                <img src="https://images.unsplash.com/photo-1570295999919-56ceb5ecca61?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="学习助手">
                            </div>
                            <div class="chat-info">
                                <div class="chat-name">学习助手</div>
                                <div class="chat-preview">准备好今天的学习计划了吗？</div>
                            </div>
                        </div>
                        
                        <div class="chat-item">
                            <div class="chat-avatar">
                                <img src="https://images.unsplash.com/photo-1564564321837-a57b7070ac4f?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="游戏伙伴">
                            </div>
                            <div class="chat-info">
                                <div class="chat-name">游戏伙伴</div>
                                <div class="chat-preview">一起来玩个游戏吧！</div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- 联系人页 -->
                <div class="page" id="contacts-page">
                    <div class="chat-list">
                        <div class="chat-item">
                            <div class="chat-avatar">
                                <img src="https://images.unsplash.com/photo-1589254065878-42c9da997008?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="小爱同学">
                            </div>
                            <div class="chat-info">
                                <div class="chat-name">小爱同学</div>
                            </div>
                        </div>
                        
                        <div class="chat-item">
                            <div class="chat-avatar">
                                <img src="https://images.unsplash.com/photo-1570295999919-56ceb5ecca61?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="学习助手">
                            </div>
                            <div class="chat-info">
                                <div class="chat-name">学习助手</div>
                            </div>
                        </div>
                        
                        <div class="chat-item">
                            <div class="chat-avatar">
                                <img src="https://images.unsplash.com/photo-1564564321837-a57b7070ac4f?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="游戏伙伴">
                            </div>
                            <div class="chat-info">
                                <div class="chat-name">游戏伙伴</div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- 发现页 -->
                <div class="page" id="discover-page">
                    <div class="chat-list">
                        <div class="chat-item" id="go-to-moments">
                            <i class="fas fa-compass" style="margin-right: 15px; color: #ff7bac;"></i>
                            <div class="chat-info">
                                <div class="chat-name">朋友圈</div>
                            </div>
                            <i class="fas fa-chevron-right" style="color: #ccc;"></i>
                        </div>
                        
                        <div class="chat-item">
                            <i class="fas fa-qrcode" style="margin-right: 15px; color: #ff7bac;"></i>
                            <div class="chat-info">
                                <div class="chat-name">扫一扫</div>
                            </div>
                            <i class="fas fa-chevron-right" style="color: #ccc;"></i>
                        </div>
                    </div>
                </div>
                
                <!-- 我的页 -->
                <div class="page" id="me-page">
                    <div class="settings-container">
                        <div class="setting-section">
                            <div class="avatar-upload">
                                <div class="avatar-preview" id="user-avatar-preview">
                                    <img src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="用户头像">
                                </div>
                                <button class="upload-btn" id="upload-user-avatar">更换头像</button>
                                <input type="file" id="user-avatar-input" class="hidden-file-input" accept="image/*">
                            </div>
                            
                            <div class="input-group">
                                <label>我的昵称</label>
                                <input type="text" value="微信用户" id="user-name">
                            </div>
                            
                            <div class="input-group">
                                <label>个性签名</label>
                                <input type="text" value="这个人很懒，什么都没留下" id="user-status">
                            </div>
                        </div>
                        
                        <div class="setting-section">
                            <div class="setting-title">AI角色设置</div>
                            
                            <div class="input-group">
                                <label>反代API地址</label>
                                <input type="text" placeholder="请输入反代地址" id="api-url">
                            </div>
                            
                            <div class="input-group">
                                <label>API密钥</label>
                                <input type="password" placeholder="请输入API密钥" id="api-key">
                            </div>
                            
                            <div class="avatar-upload">
                                <div class="avatar-preview" id="ai-avatar-preview">
                                    <img src="https://images.unsplash.com/photo-1589254065878-42c9da997008?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="AI头像">
                                </div>
                                <button class="upload-btn" id="upload-ai-avatar">更换AI头像</button>
                                <input type="file" id="ai-avatar-input" class="hidden-file-input" accept="image/*">
                            </div>
                            
                            <div class="input-group">
                                <label>AI角色名称</label>
                                <input type="text" value="小爱同学" id="ai-name">
                            </div>
                            
                            <div class="input-group">
                                <label>AI角色设定</label>
                                <textarea id="ai-personality">你是一个友善的AI助手，喜欢帮助用户解决问题，语气友好且活泼。</textarea>
                            </div>
                            
                            <button class="save-btn" id="save-settings">保存设置</button>
                        </div>
                    </div>
                </div>
                
                <!-- 聊天对话框 -->
                <div class="page" id="chat-detail-page">
                    <div class="chat-container">
                        <div class="chat-messages">
                            <div class="message">
                                <div class="message-avatar">
                                    <img src="https://images.unsplash.com/photo-1589254065878-42c9da997008?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="小爱同学">
                                </div>
                                <div class="message-content">
                                    你好！我是小爱同学，很高兴和你聊天！
                                </div>
                            </div>
                            
                            <div class="message self">
                                <div class="message-avatar">
                                    <img src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="用户">
                                </div>
                                <div class="message-content">
                                    你好呀，今天天气真不错！
                                </div>
                            </div>
                            
                            <div class="message">
                                <div class="message-avatar">
                                    <img src="https://images.unsplash.com/photo-1589254065878-42c9da997008?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="小爱同学">
                                </div>
                                <div class="message-content">
                                    是的呢！这样的天气很适合出去散步或者进行户外活动。你有什么计划吗？
                                </div>
                            </div>
                        </div>
                        
                        <div class="chat-input">
                            <input type="text" placeholder="输入消息..." id="message-input">
                            <button id="send-message"><i class="fas fa-paper-plane"></i></button>
                        </div>
                    </div>
                </div>
                
                <!-- 朋友圈详情 -->
                <div class="page" id="moments-page">
                    <div class="moments-header">
                        <img src="https://images.unsplash.com/photo-1516483638261-f4dbaf036963?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60" class="moments-bg" id="moments-bg">
                        <div class="moments-user">
                            <div class="moments-avatar" id="moments-user-avatar">
                                <img src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="用户头像">
                            </div>
                            <div class="moments-name" id="moments-user-name">微信用户</div>
                        </div>
                        <input type="file" id="moments-bg-input" class="hidden-file-input" accept="image/*">
                        <button class="upload-btn" id="change-moments-bg" style="position: absolute; top: 10px; right: 10px; padding: 5px 10px;">更换背景</button>
                    </div>
                    
                    <div class="moments-list">
                        <div class="moment">
                            <div class="moment-user">
                                <div class="moment-avatar">
                                    <img src="https://images.unsplash.com/photo-1589254065878-42c9da997008?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="小爱同学">
                                </div>
                                <div>小爱同学</div>
                            </div>
                            <div class="moment-content">
                                今天发现了一个很棒的咖啡馆，咖啡香浓，环境优雅，非常适合下午读书或者和朋友小聚！
                            </div>
                            <img src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60" class="moment-img">
                            <div class="moment-actions">
                                <span>2分钟前</span>
                                <span>
                                    <i class="far fa-heart"></i> 12
                                    <i class="far fa-comment" style="margin-left: 10px;"></i> 3
                                </span>
                            </div>
                        </div>
                        
                        <div class="moment">
                            <div class="moment-user">
                                <div class="moment-avatar">
                                    <img src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80" alt="用户">
                                </div>
                                <div>我</div>
                            </div>
                            <div class="moment-content">
                                周末去爬山了，山顶的风景真是太美了！
                            </div>
                            <img src="https://images.unsplash.com/photo-1418065460487-3e41a6c84dc5?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60" class="moment-img">
                            <div class="moment-actions">
                                <span>1小时前</span>
                                <span>
                                    <i class="fas fa-heart" style="color: #ff7bac;"></i> 28
                                    <i class="far fa-comment" style="margin-left: 10px;"></i> 5
                                </span>
                            </div>
                            
                            <div class="moment-comments">
                                <div class="comment">
                                    <span class="comment-name">小爱同学: </span>
                                    <span class="comment-content">照片拍得真漂亮！看起来是个很不错的徒步路线呢！</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="tab-bar">
                <div class="tab active" data-page="chats-page">
                    <i class="fas fa-comment"></i>
                    <span>微信</span>
                </div>
                <div class="tab" data-page="contacts-page">
                    <i class="fas fa-address-book"></i>
                    <span>通讯录</span>
                </div>
                <div class="tab" data-page="discover-page">
                    <i class="fas fa-compass"></i>
                    <span>发现</span>
                </div>
                <div class="tab" data-page="me-page">
                    <i class="fas fa-user"></i>
                    <span>我</span>
                </div>
            </div>
        </div>
    </div>
    
    <!-- 模态框 -->
    <div class="modal" id="settings-modal">
        <div class="modal-content">
            <div class="modal-title">添加角色</div>
            
            <div class="input-group">
                <label>角色名称</label>
                <input type="text" placeholder="请输入角色名称">
            </div>
            
            <div class="input-group">
                <label>角色描述</label>
                <textarea placeholder="请输入角色描述"></textarea>
            </div>
            
            <div class="avatar-upload">
                <div class="avatar-preview">
                    <i class="fas fa-user"></i>
                </div>
                <button class="upload-btn">选择头像</button>
            </div>
            
            <div class="modal-buttons">
                <button class="modal-btn secondary" id="close-modal">取消</button>
                <button class="modal-btn primary">保存</button>
            </div>
        </div>
    </div>

    <script>
        // 存储对象URL，以便之后可以撤销它们
        const objectURLs = {
            userAvatar: null,
            aiAvatar: null,
            momentsBg: null
        };
        
        // 切换标签页
        document.querySelectorAll('.tab').forEach(tab => {
            tab.addEventListener('click', () => {
                // 移除所有active类
                document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
                
                // 添加active类到当前标签
                tab.classList.add('active');
                const pageId = tab.getAttribute('data-page');
                document.getElementById(pageId).classList.add('active');
            });
        });
        
        // 显示聊天详情
        document.querySelectorAll('.chat-item').forEach(item => {
            item.addEventListener('click', () => {
                // 排除朋友圈项
                if (!item.id || item.id !== 'go-to-moments') {
                    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
                    document.getElementById('chat-detail-page').classList.add('active');
                }
            });
        });
        
        // 显示朋友圈
        document.getElementById('go-to-moments').addEventListener('click', () => {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById('moments-page').classList.add('active');
        });
        
        // 显示设置模态框
        document.getElementById('showSettings').addEventListener('click', () => {
            document.getElementById('settings-modal').style.display = 'flex';
        });
        
        // 关闭模态框
        document.getElementById('close-modal').addEventListener('click', () => {
            document.getElementById('settings-modal').style.display = 'none';
        });
        
        // 发送消息功能
        document.getElementById('send-message').addEventListener('click', sendMessage);
        
        // 按Enter发送消息
        document.getElementById('message-input').addEventListener('keypress', (e) => {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });
        
        function sendMessage() {
            const input = document.getElementById('message-input');
            const message = input.value.trim();
            
            if (message) {
                const messagesContainer = document.querySelector('.chat-messages');
                
                // 添加用户消息
                const userMessage = document.createElement('div');
                userMessage.className = 'message self';
                userMessage.innerHTML = `
                    <div class="message-avatar">
                        <img src="${objectURLs.userAvatar || 'https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80'}" alt="用户">
                    </div>
                    <div class="message-content">${message}</div>
                `;
                
                messagesContainer.appendChild(userMessage);
                input.value = '';
                
                // 滚动到底部
                messagesContainer.scrollTop = messagesContainer.scrollHeight;
                
                // 模拟AI回复
                setTimeout(() => {
                    const aiMessage = document.createElement('div');
                    aiMessage.className = 'message';
                    aiMessage.innerHTML = `
                        <div class="message-avatar">
                            <img src="${objectURLs.aiAvatar || 'https://images.unsplash.com/photo-1589254065878-42c9da997008?ixlib=rb-1.2.1&auto=format&fit=crop&w=100&q=80'}" alt="小爱同学">
                        </div>
                        <div class="message-content">感谢您的消息！这是一个模拟回复。在实际应用中，这里会显示AI根据您的消息生成的内容。</div>
                    `;
                    
                    messagesContainer.appendChild(aiMessage);
                    
                    // 滚动到底部
                    messagesContainer.scrollTop = messagesContainer.scrollHeight;
                }, 1000);
            }
        }
        
        // 用户头像上传
        document.getElementById('upload-user-avatar').addEventListener('click', () => {
            document.getElementById('user-avatar-input').click();
        });
        
        document.getElementById('user-avatar-input').addEventListener('change', function(e) {
            if (this.files && this.files[0]) {
                // 撤销之前的对象URL以释放内存
                if (objectURLs.userAvatar) {
                    URL.revokeObjectURL(objectURLs.userAvatar);
                }
                
                // 创建新的对象URL
                objectURLs.userAvatar = URL.createObjectURL(this.files[0]);
                
                // 更新预览
                const preview = document.getElementById('user-avatar-preview');
                preview.innerHTML = `<img src="${objectURLs.userAvatar}" alt="用户头像">`;
                
                // 更新聊天界面中的头像
                document.querySelectorAll('.message-avatar img').forEach(img => {
                    if (img.alt === '用户') {
                        img.src = objectURLs.userAvatar;
                    }
                });
                
                // 更新朋友圈中的头像
                const momentsAvatar = document.querySelector('#moments-user-avatar img');
                if (momentsAvatar) {
                    momentsAvatar.src = objectURLs.userAvatar;
                }
            }
        });
        
        // AI头像上传
        document.getElementById('upload-ai-avatar').addEventListener('click', () => {
            document.getElementById('ai-avatar-input').click();
        });
        
        document.getElementById('ai-avatar-input').addEventListener('change', function(e) {
            if (this.files && this.files[0]) {
                // 撤销之前的对象URL以释放内存
                if (objectURLs.aiAvatar) {
                    URL.revokeObjectURL(objectURLs.aiAvatar);
                }
                
                // 创建新的对象URL
                objectURLs.aiAvatar = URL.createObjectURL(this.files[0]);
                
                // 更新预览
                const preview = document.getElementById('ai-avatar-preview');
                preview.innerHTML = `<img src="${objectURLs.aiAvatar}" alt="AI头像">`;
                
                // 更新聊天界面中的AI头像
                document.querySelectorAll('.message-avatar img').forEach(img => {
                    if (img.alt === '小爱同学') {
                        img.src = objectURLs.aiAvatar;
                    }
                });
                
                // 更新聊天列表中的AI头像
                document.querySelectorAll('.chat-avatar img').forEach(img => {
                    if (img.alt === '小爱同学' || img.alt === '学习助手' || img.alt === '游戏伙伴') {
                        img.src = objectURLs.aiAvatar;
                    }
                });
            }
        });
        
        // 朋友圈背景更换
        document.getElementById('change-moments-bg').addEventListener('click', () => {
            document.getElementById('moments-bg-input').click();
        });
        
        document.getElementById('moments-bg-input').addEventListener('change', function(e) {
            if (this.files && this.files[0]) {
                // 撤销之前的对象URL以释放内存
                if (objectURLs.momentsBg) {
                    URL.revokeObjectURL(objectURLs.momentsBg);
                }
                
                // 创建新的对象URL
                objectURLs.momentsBg = URL.createObjectURL(this.files[0]);
                
                // 更新背景
                document.getElementById('moments-bg').src = objectURLs.momentsBg;
            }
        });
        
        // 保存设置
        document.getElementById('save-settings').addEventListener('click', function() {
            // 更新用户名
            const userName = document.getElementById('user-name').value;
            document.getElementById('moments-user-name').textContent = userName;
            
            // 在实际应用中，这里会保存所有设置到本地存储或服务器
            alert('设置已保存！');
        });
        
        // 页面卸载时撤销所有对象URL
        window.addEventListener('beforeunload', function() {
            for (const key in objectURLs) {
                if (objectURLs[key]) {
                    URL.revokeObjectURL(objectURLs[key]);
                }
            }
        });
    </script>
</body>
</html>