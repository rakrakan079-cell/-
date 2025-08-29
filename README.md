📦 مشروع: شات الأماني (chat_alamani)

========================================
🔹 1. ملف pubspec.yaml
----------------------------------------
name: chat_alamani
description: تطبيق شات الأماني - غرف دردشة عربية متكامل

publish_to: 'none'

version: 1.0.0+1

environment:
  sdk: ">=2.17.0 <3.0.0"

dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.2
  provider: ^6.0.5
  google_sign_in: ^6.1.4
  flutter_facebook_auth: ^6.1.1

dev_dependencies:
  flutter_test:
    sdk: flutter

flutter:
  uses-material-design: true
  assets:
    - assets/icon.jpg
    - assets/background.jpg

========================================
🔹 2. ملف lib/main.dart
----------------------------------------
import 'package:flutter/material.dart';
import 'screens/login_screen.dart';

void main() {
  runApp(ChatAlamaniApp());
}

class ChatAlamaniApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'شات الأماني',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.light(),
      darkTheme: ThemeData.dark(),
      themeMode: ThemeMode.system,
      home: LoginScreen(),
    );
  }
}

========================================
🔹 3. ملف lib/screens/login_screen.dart
----------------------------------------
import 'package:flutter/material.dart';
import 'rooms_screen.dart';

class LoginScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        decoration: BoxDecoration(
          image: DecorationImage(
            image: AssetImage("assets/background.jpg"),
            fit: BoxFit.cover,
          ),
        ),
        child: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              ElevatedButton(
                onPressed: () {
                  Navigator.pushReplacement(
                    context,
                    MaterialPageRoute(builder: (_) => RoomsScreen()),
                  );
                },
                child: Text("تسجيل الدخول كزائر"),
              ),
              SizedBox(height: 10),
              ElevatedButton(
                onPressed: () {
                  // تسجيل دخول جوجل (مستقبلاً)
                },
                child: Text("تسجيل الدخول بجوجل"),
              ),
              SizedBox(height: 10),
              ElevatedButton(
                onPressed: () {
                  // تسجيل دخول فيسبوك (مستقبلاً)
                },
                child: Text("تسجيل الدخول بفيسبوك"),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

========================================
🔹 4. ملف lib/screens/rooms_screen.dart
----------------------------------------
import 'package:flutter/material.dart';
import 'chat_screen.dart';
import 'profile_screen.dart';
import 'leaderboard_screen.dart';
import 'game_screen.dart';
import 'posts_screen.dart';

class RoomsScreen extends StatelessWidget {
  final List<String> rooms = [
    "السعودية",
    "الإمارات",
    "الكويت",
    "قطر",
    "البحرين",
    "عمان",
    "مصر",
    "الأردن",
    "المغرب",
    "العراق"
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("غرف شات الأماني"),
        actions: [
          IconButton(
            icon: Icon(Icons.emoji_events),
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(builder: (_) => LeaderboardScreen()),
              );
            },
          ),
          IconButton(
            icon: Icon(Icons.person),
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(builder: (_) => ProfileScreen()),
              );
            },
          ),
        ],
      ),
      body: ListView.builder(
        itemCount: rooms.length,
        itemBuilder: (context, index) {
          return Card(
            child: ListTile(
              leading: CircleAvatar(
                backgroundImage: AssetImage("assets/icon.jpg"),
              ),
              title: Text(rooms[index]),
              onTap: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(
                    builder: (_) => ChatScreen(roomName: rooms[index]),
                  ),
                );
              },
            ),
          );
        },
      ),
      drawer: Drawer(
        child: ListView(
          children: [
            DrawerHeader(
              decoration: BoxDecoration(color: Colors.blue),
              child: Text("القائمة", style: TextStyle(color: Colors.white)),
            ),
            ListTile(
              title: Text("اللعبة"),
              onTap: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (_) => GameScreen()),
                );
              },
            ),
            ListTile(
              title: Text("المنشورات"),
              onTap: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (_) => PostsScreen()),
                );
              },
            ),
          ],
        ),
      ),
    );
  }
}

========================================
🔹 5. ملف lib/screens/chat_screen.dart
----------------------------------------
import 'package:flutter/material.dart';

class ChatScreen extends StatefulWidget {
  final String roomName;

  ChatScreen({required this.roomName});

  @override
  _ChatScreenState createState() => _ChatScreenState();
}

class _ChatScreenState extends State<ChatScreen> {
  final TextEditingController _controller = TextEditingController();
  final List<String> messages = [];
  int xp = 0;

  final bannedWords = ["سب", "شتم", "قذف", "عري", "جنس", "قتل"];

  void sendMessage() {
    if (_controller.text.isNotEmpty) {
      String msg = _controller.text;

      // فلترة الكلمات
      for (var word in bannedWords) {
        if (msg.contains(word)) {
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(content: Text("⚠️ ممنوع نشر كلمات غير لائقة")),
          );
          _controller.clear();
          return;
        }
      }

      setState(() {
        messages.add(msg);
        xp += 5; // كل رسالة = 5 XP
      });
      _controller.clear();
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("غرفة ${widget.roomName}")),
      body: Container(
        decoration: BoxDecoration(
          image: DecorationImage(
            image: AssetImage("assets/background.jpg"),
            fit: BoxFit.cover,
          ),
        ),
        child: Column(
          children: [
            Expanded(
              child: ListView.builder(
                itemCount: messages.length,
                itemBuilder: (context, index) {
                  return ListTile(
                    title: Align(
                      alignment: Alignment.centerRight,
                      child: Container(
                        padding: EdgeInsets.all(10),
                        margin: EdgeInsets.symmetric(vertical: 4),
                        decoration: BoxDecoration(
                          color: Colors.blue.withOpacity(0.7),
                          borderRadius: BorderRadius.circular(10),
                        ),
                        child: Text(
                          messages[index],
                          style: TextStyle(color: Colors.white),
                        ),
                      ),
                    ),
                  );
                },
              ),
            ),
            Padding(
              padding: EdgeInsets.all(8),
              child: Row(
                children: [
                  Expanded(
                    child: TextField(
                      controller: _controller,
                      decoration: InputDecoration(
                        hintText: "اكتب رسالتك...",
                        border: OutlineInputBorder(),
                      ),
                    ),
                  ),
                  IconButton(
                    icon: Icon(Icons.send),
                    onPressed: sendMessage,
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

========================================
🔹 6. ملف lib/screens/profile_screen.dart
----------------------------------------
import 'package:flutter/material.dart';

class ProfileScreen extends StatelessWidget {
  final String username = "ضيف";
  final int xp = 120;
  final int level = 12;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("الملف الشخصي")),
      body: Center(
        child: Card(
          elevation: 5,
          margin: EdgeInsets.all(20),
          child: Padding(
            padding: EdgeInsets.all(20),
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                CircleAvatar(radius: 40, backgroundImage: AssetImage("assets/icon.jpg")),
                SizedBox(height: 10),
                Text(username, style: TextStyle(fontSize: 22)),
                Text("المستوى: $level"),
                Text("XP: $xp"),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

========================================
🔹 7. ملف lib/screens/leaderboard_screen.dart
----------------------------------------
import 'package:flutter/material.dart';

class LeaderboardScreen extends StatelessWidget {
  final List<Map<String, dynamic>> topUsers = [
    {"name": "ضيف 1", "xp": 300},
    {"name": "ضيف 2", "xp": 250},
    {"name": "ضيف 3", "xp": 200},
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("لوحة الشرف")),
      body: ListView.builder(
        itemCount: topUsers.length,
        itemBuilder: (context, index) {
          return ListTile(
            leading: CircleAvatar(child: Text("${index + 1}")),
            title: Text(topUsers[index]["name"]),
            trailing: Text("XP: ${topUsers[index]["xp"]}"),
          );
        },
      ),
    );
  }
}

========================================
🔹 8. ملف lib/screens/game_screen.dart (لعبة XO)
----------------------------------------
import 'package:flutter/material.dart';

class GameScreen extends StatefulWidget {
  @override
  _GameScreenState createState() => _GameScreenState();
}

class _GameScreenState extends State<GameScreen> {
  List<String> board = List.filled(9, "");
  String currentPlayer = "X";

  void playMove(int index) {
    if (board[index] == "") {
      setState(() {
        board[index] = currentPlayer;
        currentPlayer = currentPlayer == "X" ? "O" : "X";
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("لعبة XO")),
      body: GridView.builder(
        gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 3),
        itemCount: 9,
        itemBuilder: (context, index) {
          return GestureDetector(
            onTap: () => playMove(index),
            child: Container(
              margin: EdgeInsets.all(4),
              decoration: BoxDecoration(
                color: Colors.blue[100],
                border: Border.all(color: Colors.black),
              ),
              child: Center(
                child: Text(
                  board[index],
                  style: TextStyle(fontSize: 40),
                ),
              ),
            ),
          );
        },
      ),
    );
  }
}

========================================
🔹 9. ملف lib/screens/posts_screen.dart
----------------------------------------
import 'package:flutter/material.dart';

class PostsScreen extends StatefulWidget {
  @override
  _PostsScreenState createState() => _PostsScreenState();
}

class _PostsScreenState extends State<PostsScreen> {
  final TextEditingController _controller = TextEditingController();
  final List<String> posts = [];

  final bannedWords = ["سب", "شتم", "قذف", "عري", "جنس", "قتل"];

  void addPost() {
    String text = _controller.text;
    for (var word in bannedWords) {
      if (text.contains(word)) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text("⚠️ ممنوع نشر منشورات غير لائقة")),
        );
        _controller.clear();
        return;
      }
    }
    setState(() {
      posts.add(text);
    });
    _controller.clear();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("المنشورات")),
      body: Column(
        children: [
          Padding(
            padding: EdgeInsets.all(8),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _controller,
                    decoration: InputDecoration(
                      hintText: "اكتب منشورك...",
                      border: OutlineInputBorder(),
                    ),
                  ),
                ),
                IconButton(
                  icon: Icon(Icons.send),
                  onPressed: addPost,
                ),
              ],
            ),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: posts.length,
              itemBuilder: (context, index) {
                return Card(
                  child: ListTile(
                    title: Text(posts[index]),
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}

========================================
🔹 10. الصور (ضعها في مجلد assets/)
----------------------------------------
📌 icon.jpg → شعار التطبيق (الصورة اللي عطيتني).  
📌 background.jpg → الخلفية لكل الغرف.  

========================================
📌 خطوات رفع المشروع وتجربة التطبيق
----------------------------------------
1. انسخ هذا الملف بالكامل.  
2. في GitHub → أنشئ مستودع اسمه **chat_alamani**.  
3. أنشئ مجلدات:
   - lib/screens
   - assets
4. انسخ الأكواد أعلاه إلى ملفاتها.  
5. ضع الصور (icon.jpg, background.jpg) في مجلد assets.  
6. احفظ وادفع (commit + push).  
7. ادخل Codemagic → اربط المستودع → اضغط Build Android.  
8. حمل ملف APK الناتج وجربه على جوالك 🎉.  
# -
