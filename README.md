import 'package:flutter/material.dart';

void main() {
  runApp(const AnimationApp());
}

class AnimationApp extends StatefulWidget {
  const AnimationApp({super.key});

  @override
  State<AnimationApp> createState() => _AnimationAppState();
}

class _AnimationAppState extends State<AnimationApp> {
  ThemeMode _themeMode = ThemeMode.light;
  Color _textColor = Colors.black;

  void _toggleTheme(bool isDark) {
    setState(() {
      _themeMode = isDark ? ThemeMode.dark : ThemeMode.light;
    });
  }

  void _updateTextColor(Color newColor) {
    setState(() {
      _textColor = newColor;
    });
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Animation Showcase',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        brightness: Brightness.light,
        primarySwatch: Colors.blue,
        appBarTheme: const AppBarTheme(elevation: 4, centerTitle: true),
        useMaterial3: true,
      ),
      darkTheme: ThemeData(
        brightness: Brightness.dark,
        primaryColor: Colors.indigo,
        appBarTheme: const AppBarTheme(elevation: 4, centerTitle: true),
        scaffoldBackgroundColor: Colors.black87,
        useMaterial3: true,
      ),
      themeMode: _themeMode,
      home: AnimationHomePage(
        themeMode: _themeMode,
        toggleTheme: _toggleTheme,
        textColor: _textColor,
        updateTextColor: _updateTextColor,
      ),
    );
  }
}

class AnimationHomePage extends StatefulWidget {
  final ThemeMode themeMode;
  final Function(bool) toggleTheme;
  final Color textColor;
  final Function(Color) updateTextColor;

  const AnimationHomePage({
    super.key,
    required this.themeMode,
    required this.toggleTheme,
    required this.textColor,
    required this.updateTextColor,
  });

  @override
  State<AnimationHomePage> createState() => _AnimationHomePageState();
}

class _AnimationHomePageState extends State<AnimationHomePage> {
  final PageController _pageController = PageController();

  void _showColorPickerDialog() {
    showDialog(
      context: context,
      builder: (BuildContext context) {
        return AlertDialog(
          title: const Text('Choose Text Color'),
          content: Wrap(
            spacing: 8.0,
            runSpacing: 8.0,
            children: [
              _buildColorOption(Colors.red),
              _buildColorOption(Colors.green),
              _buildColorOption(Colors.blue),
              _buildColorOption(Colors.yellow),
              _buildColorOption(Colors.purple),
              _buildColorOption(Colors.orange),
              _buildColorOption(Colors.white),
              _buildColorOption(Colors.black),
            ],
          ),
          actions: <Widget>[
            TextButton(
              onPressed: () => Navigator.of(context).pop(),
              child: const Text('Close'),
            ),
          ],
        );
      },
    );
  }

  Widget _buildColorOption(Color color) {
    return GestureDetector(
      onTap: () {
        widget.updateTextColor(color);
        Navigator.of(context).pop();
      },
      child: Container(
        width: 40,
        height: 40,
        decoration: BoxDecoration(
          color: color,
          shape: BoxShape.circle,
          border: Border.all(
            color: color == Colors.white ? Colors.grey : Colors.transparent,
            width: 2,
          ),
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    final isDark = widget.themeMode == ThemeMode.dark;

    return Scaffold(
      appBar: AppBar(
        title: const Text('Animation Workshop'),
        backgroundColor: Theme.of(context).primaryColor,
        actions: [
          IconButton(
            icon: Icon(isDark ? Icons.wb_sunny : Icons.nightlight_round),
            onPressed: () => widget.toggleTheme(!isDark),
            tooltip: isDark ? 'Switch to Day Mode' : 'Switch to Night Mode',
          ),
          IconButton(
            icon: const Icon(Icons.palette),
            onPressed: _showColorPickerDialog,
            tooltip: 'Change Text Color',
          ),
        ],
      ),
      body: PageView(
        controller: _pageController,
        children: [
          FadingTextScreen(
            textColor: widget.textColor,
            title: 'Screen 1: Slow Fade (2.5s)',
            duration: const Duration(milliseconds: 2500),
          ),
          FadingImageScreen(
            textColor: widget.textColor,
            title: 'Screen 2: Image Rotation & Fast Fade (0.5s)',
            duration: const Duration(milliseconds: 500),
          ),
        ],
      ),
    );
  }
}

class FadingTextScreen extends StatefulWidget {
  final Color textColor;
  final String title;
  final Duration duration;

  const FadingTextScreen({
    super.key,
    required this.textColor,
    required this.title,
    required this.duration,
  });

  @override
  State<FadingTextScreen> createState() => _FadingTextScreenState();
}

class _FadingTextScreenState extends State<FadingTextScreen> {
  bool _isVisible = true;

  void _toggleVisibility() {
    setState(() {
      _isVisible = !_isVisible;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Stack(
      children: [
        Align(
          alignment: Alignment.center,
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Padding(
                padding: const EdgeInsets.only(bottom: 40.0),
                child: Text(
                  widget.title,
                  style: TextStyle(
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                    color: widget.textColor,
                  ),
                ),
              ),
              GestureDetector(
                onTap: _toggleVisibility,
                child: AnimatedOpacity(
                  opacity: _isVisible ? 1.0 : 0.0,
                  duration: widget.duration,
                  curve: Curves.easeInOut,
                  child: Text(
                    'Hello, Flutter! (Tap to Toggle)',
                    style: TextStyle(
                      fontSize: 32,
                      fontWeight: FontWeight.w900,
                      color: widget.textColor,
                    ),
                  ),
                ),
              ),
              const Padding(
                padding: EdgeInsets.only(top: 30.0, bottom: 20.0),
                child: Text(
                  '<< Swipe left for Image & Rotation Screen',
                  style: TextStyle(fontSize: 12),
                ),
              )
            ],
          ),
        ),
        Align(
          alignment: Alignment.bottomRight,
          child: Padding(
            padding: const EdgeInsets.all(24.0),
            child: FloatingActionButton(
              onPressed: _toggleVisibility,
              child: const Icon(Icons.play_arrow),
            ),
          ),
        ),
      ],
    );
  }
}

class FadingImageScreen extends StatefulWidget {
  final Color textColor;
  final String title;
  final Duration duration;

  const FadingImageScreen({
    super.key,
    required this.textColor,
    required this.title,
    required this.duration,
  });

  @override
  State<FadingImageScreen> createState() => _FadingImageScreenState();
}

class _FadingImageScreenState extends State<FadingImageScreen>
    with SingleTickerProviderStateMixin {
  bool _showFrame = true;
  bool _isVisible = true;

  late AnimationController _rotationController;
  late Animation<double> _rotationAnimation;

  @override
  void initState() {
    super.initState();
    _rotationController = AnimationController(
      vsync: this,
      duration: const Duration(seconds: 4), 
    )..repeat(); 

    _rotationAnimation = Tween<double>(begin: 0, end: 6.283).animate(
      CurvedAnimation(parent: _rotationController, curve: Curves.linear),
    );
  }

  @override
  void dispose() {
    _rotationController.dispose();
    super.dispose();
  }

  void _toggleVisibility() {
    setState(() {
      _isVisible = !_isVisible;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Stack(
      children: [
        SingleChildScrollView(
          padding: const EdgeInsets.all(16.0),
          child: Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              crossAxisAlignment: CrossAxisAlignment.center,
              children: [
                Padding(
                  padding: const EdgeInsets.only(bottom: 20.0),
                  child: Text(
                    widget.title,
                    textAlign: TextAlign.center,
                    style: TextStyle(
                      fontSize: 20,
                      fontWeight: FontWeight.bold,
                      color: widget.textColor,
                    ),
                  ),
                ),

                SwitchListTile(
                  title: const Text('Toggle Image Frame (Border)'),
                  value: _showFrame,
                  onChanged: (bool value) {
                    setState(() {
                      _showFrame = value;
                    });
                  },
                ),
                const SizedBox(height: 20),

                AnimatedBuilder(
                  animation: _rotationAnimation,
                  builder: (context, child) {
                    return Transform.rotate(
                      angle: _rotationAnimation.value,
                      child: Container(
                        width: 150,
                        height: 150,
                        decoration: BoxDecoration(
                          borderRadius: BorderRadius.circular(20.0),
                          border: _showFrame
                              ? Border.all(
                                  color: widget.textColor,
                                  width: 8,
                                )
                              : null,
                          image: const DecorationImage(
                            image: NetworkImage(
                                'https://picsum.photos/id/237/200/300'),
                            fit: BoxFit.cover,
                          ),
                        ),
                      ),
                    );
                  },
                ),
                const SizedBox(height: 40),

                Text(
                  'Fade Duration: ${widget.duration.inMilliseconds}ms',
                  style: TextStyle(
                    fontSize: 16,
                    color: widget.textColor.withOpacity(0.7),
                  ),
                ),
                const SizedBox(height: 10),
                GestureDetector(
                  onTap: _toggleVisibility,
                  child: AnimatedOpacity(
                    opacity: _isVisible ? 1.0 : 0.0,
                    duration: widget.duration,
                    curve: Curves.fastOutSlowIn,
                    child: Text(
                      'The Fast Fade Text (Tap to Toggle)',
                      style: TextStyle(
                        fontSize: 28,
                        fontWeight: FontWeight.w600,
                        color: widget.textColor,
                      ),
                    ),
                  ),
                ),
                const SizedBox(height: 50),
              ],
            ),
          ),
        ),
        Align(
          alignment: Alignment.bottomRight,
          child: Padding(
            padding: const EdgeInsets.all(24.0),
            child: FloatingActionButton(
              onPressed: _toggleVisibility,
              child: const Icon(Icons.play_arrow),
            ),
          ),
        ),
      ],
    );
  }
}
