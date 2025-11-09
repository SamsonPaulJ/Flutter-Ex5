import 'package:flutter/material.dart';

class Calorie {
  final double dailyLimit;
  final double breakfast;
  final double lunch;
  final double dinner;
  final double snacks;

  Calorie({
    required this.dailyLimit,
    required this.breakfast,
    required this.lunch,
    required this.dinner,
    required this.snacks,
  });
}

class CalorieInputScreen extends StatefulWidget {
  const CalorieInputScreen({super.key});

  @override
  State<CalorieInputScreen> createState() => _CalorieInputScreenState();
}

class _CalorieInputScreenState extends State<CalorieInputScreen> {
  final _formKey = GlobalKey<FormState>();
  final _dailyLimitController = TextEditingController();
  final _breakfastController = TextEditingController();
  final _lunchController = TextEditingController();
  final _dinnerController = TextEditingController();
  final _snacksController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Calorie Tracker Input"),
        backgroundColor: Colors.green,
      ),
      body: Container(
        padding: const EdgeInsets.all(20),
        child: Form(
          key: _formKey,
          child: SingleChildScrollView(
            child: Column(
              children: [
                // Daily calorie limit
                TextFormField(
                  controller: _dailyLimitController,
                  keyboardType: TextInputType.number,
                  decoration: const InputDecoration(
                    labelText: "Daily Calorie Limit (kcal):",
                    border: OutlineInputBorder(),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return "Enter your daily calorie limit";
                    }
                    if (double.tryParse(value)! <= 0) {
                      return "Enter a positive number";
                    }
                    return null;
                  },
                ),
                const SizedBox(height: 20),

                // Breakfast calories
                TextFormField(
                  controller: _breakfastController,
                  keyboardType: TextInputType.number,
                  decoration: const InputDecoration(
                    labelText: "Breakfast Calories:",
                    border: OutlineInputBorder(),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return "Enter your breakfast calories";
                    }
                    return null;
                  },
                ),
                const SizedBox(height: 20),

                // Lunch calories
                TextFormField(
                  controller: _lunchController,
                  keyboardType: TextInputType.number,
                  decoration: const InputDecoration(
                    labelText: "Lunch Calories:",
                    border: OutlineInputBorder(),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return "Enter your lunch calories";
                    }
                    return null;
                  },
                ),
                const SizedBox(height: 20),

                // Dinner calories
                TextFormField(
                  controller: _dinnerController,
                  keyboardType: TextInputType.number,
                  decoration: const InputDecoration(
                    labelText: "Dinner Calories:",
                    border: OutlineInputBorder(),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return "Enter your dinner calories";
                    }
                    return null;
                  },
                ),
                const SizedBox(height: 20),

                // Snacks calories
                TextFormField(
                  controller: _snacksController,
                  keyboardType: TextInputType.number,
                  decoration: const InputDecoration(
                    labelText: "Snacks Calories:",
                    border: OutlineInputBorder(),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return "Enter your snacks calories";
                    }
                    return null;
                  },
                ),
                const SizedBox(height: 30),

                // Submit Button
                ElevatedButton(
                  style: ElevatedButton.styleFrom(
                    backgroundColor: Colors.green,
                    foregroundColor: Colors.white,
                  ),
                  onPressed: () {
                    if (_formKey.currentState!.validate()) {
                      final calorie = Calorie(
                        dailyLimit: double.parse(_dailyLimitController.text),
                        breakfast: double.parse(_breakfastController.text),
                        lunch: double.parse(_lunchController.text),
                        dinner: double.parse(_dinnerController.text),
                        snacks: double.parse(_snacksController.text),
                      );
                      Navigator.pushNamed(
                        context,
                        '/result',
                        arguments: calorie,
                      );
                    }
                  },
                  child: const Text("Submit Details"),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

class CalorieResultScreen extends StatelessWidget {
  const CalorieResultScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final calorie = ModalRoute.of(context)!.settings.arguments as Calorie;

    final double totalConsumed =
        calorie.breakfast + calorie.lunch + calorie.dinner + calorie.snacks;

    final double remaining = calorie.dailyLimit - totalConsumed;

    return Scaffold(
      appBar: AppBar(
        title: const Text("Calorie Report"),
        backgroundColor: Colors.green,
        foregroundColor: Colors.white,
      ),
      body: Container(
        padding: const EdgeInsets.all(20),
        child: Column(
          children: [
            Card(
              elevation: 4,
              margin: const EdgeInsets.all(10),
              child: ListTile(
                leading: const Icon(Icons.bolt),
                title: const Text("Daily Limit (kcal)"),
                subtitle: Text("${calorie.dailyLimit} kcal"),
              ),
            ),
            Card(
              elevation: 4,
              margin: const EdgeInsets.all(10),
              child: ListTile(
                leading: const Icon(Icons.breakfast_dining),
                title: const Text("Breakfast"),
                subtitle: Text("${calorie.breakfast} kcal"),
              ),
            ),
            Card(
              elevation: 4,
              margin: const EdgeInsets.all(10),
              child: ListTile(
                leading: const Icon(Icons.lunch_dining),
                title: const Text("Lunch"),
                subtitle: Text("${calorie.lunch} kcal"),
              ),
            ),
            Card(
              elevation: 4,
              margin: const EdgeInsets.all(10),
              child: ListTile(
                leading: const Icon(Icons.dinner_dining),
                title: const Text("Dinner"),
                subtitle: Text("${calorie.dinner} kcal"),
              ),
            ),
            Card(
              elevation: 4,
              margin: const EdgeInsets.all(10),
              child: ListTile(
                leading: const Icon(Icons.local_cafe),
                title: const Text("Snacks"),
                subtitle: Text("${calorie.snacks} kcal"),
              ),
            ),
            Card(
              elevation: 4,
              margin: const EdgeInsets.all(10),
              child: ListTile(
                leading: const Icon(Icons.fitness_center),
                title: const Text("Total Consumed"),
                subtitle: Text("$totalConsumed kcal"),
              ),
            ),
            Card(
              elevation: 4,
              margin: const EdgeInsets.all(10),
              child: ListTile(
                leading: const Icon(Icons.health_and_safety),
                title: const Text("Remaining Calories"),
                subtitle: remaining >= 0
                    ? Text(
                        "${remaining.toStringAsFixed(2)} kcal left",
                        style: const TextStyle(color: Colors.green),
                      )
                    : Text(
                        "Exceeded by ${(-remaining).toStringAsFixed(2)} kcal",
                        style: const TextStyle(color: Colors.red),
                      ),
                trailing: remaining >= 0
                    ? const Text(
                        "Good!",
                        style: TextStyle(
                            color: Colors.green,
                            fontWeight: FontWeight.bold,
                            fontSize: 15),
                      )
                    : const Text(
                        "Over Limit!",
                        style: TextStyle(
                            color: Colors.red,
                            fontWeight: FontWeight.bold,
                            fontSize: 15),
                      ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

void main() {
  runApp(const CalorieTrackerApp());
}

class CalorieTrackerApp extends StatelessWidget {
  const CalorieTrackerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Calorie Tracker',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.green),
      ),
      initialRoute: '/',
      routes: {
        '/': (context) => const CalorieInputScreen(),
        '/result': (context) => const CalorieResultScreen(),
      },
    );
  }
}
