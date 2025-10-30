# ET-574-m-HW4
# [Your Name]
# [Your QCC ID]

import random

class Die:
    """Represents a single die with a given number of sides."""
    def __init__(self, sides=6):
        """Initializes the die with a default of 6 sides."""
        self.sides = sides

    def roll(self):
        """Returns a random integer from 1 to the number of sides."""
        return random.randint(1, self.sides)

class DiceGame:
    """Manages the logic for a simple dice game."""
    def __init__(self):
        """Creates two Die objects for the game."""
        self.die1 = Die()
        self.die2 = Die()

    def evaluate_roll(self, total):
        """Determines the outcome based on the total of two dice."""
        if total in (7, 11):
            return "Win"
        elif total in (2, 3, 12):
            return "Lose"
        else:
            return "Roll Again"

    def play_round(self):
        """Rolls both dice and returns their values, total, and result."""
        roll1 = self.die1.roll()
        roll2 = self.die2.roll()
        total = roll1 + roll2
        result = self.evaluate_roll(total)
        return roll1, roll2, total, result

def main():
    """Implements a console menu to play the dice game."""
    game = DiceGame()
    while True:
        print("\n--- Dice Game Menu ---")
        print("1. Play a round")
        print("2. Exit")
        
        choice = input("Enter your choice (1 or 2): ")

        if choice == '1':
            die1_val, die2_val, total, result = game.play_round()
            print(f"\nRolled: {die1_val} and {die2_val}")
            print(f"Total: {total}")
            print(f"Result: {result}")
        elif choice == '2':
            print("Thanks for playing!")
            break
        else:
            print("Invalid choice. Please enter 1 or 2.")

if __name__ == "__main__":
    main()
# [Your Name]
# [Your QCC ID]

import unittest
from main import Die, DiceGame

class TestDiceGame(unittest.TestCase):

    def setUp(self):
        """Set up a new DiceGame object for each test."""
        self.game = DiceGame()

    # --- Starter Test Cases ---
    def test_die_roll_bounds(self):
        """Test that a single die roll is within the valid range (1-6)."""
        d = Die()
        for _ in range(100):
            roll = d.roll()
            self.assertGreaterEqual(roll, 1)
            self.assertLessEqual(roll, 6)

    def test_outcome_evaluation(self):
        """Test the win, lose, and roll again conditions."""
        self.assertEqual(self.game.evaluate_roll(7), "Win")
        self.assertEqual(self.game.evaluate_roll(11), "Win")
        self.assertEqual(self.game.evaluate_roll(2), "Lose")
        self.assertEqual(self.game.evaluate_roll(3), "Lose")
        self.assertEqual(self.game.evaluate_roll(12), "Lose")
        self.assertEqual(self.game.evaluate_roll(4), "Roll Again")
        self.assertEqual(self.game.evaluate_roll(10), "Roll Again")

    def test_play_round_result_structure(self):
        """Test that play_round returns a tuple with four elements."""
        result = self.game.play_round()
        self.assertIsInstance(result, tuple)
        self.assertEqual(len(result), 4)

    # --- Additional Student-Added Test Cases ---
    def test_dicegame_initialization(self):
        """Verify that DiceGame initializes two Die objects."""
        self.assertIsInstance(self.game.die1, Die)
        self.assertIsInstance(self.game.die2, Die)
        self.assertEqual(self.game.die1.sides, 6)
        self.assertEqual(self.game.die2.sides, 6)

    def test_play_round_total_calculation(self):
        """Ensure the total is correctly calculated from the two dice rolls."""
        for _ in range(100): # Run multiple times for robustness
            die1_val, die2_val, total, result = self.game.play_round()
            self.assertEqual(total, die1_val + die2_val)

    def test_play_round_return_types(self):
        """Check that play_round returns values of the correct data types."""
        die1_val, die2_val, total, result = self.game.play_round()
        self.assertIsInstance(die1_val, int)
        self.assertIsInstance(die2_val, int)
        self.assertIsInstance(total, int)
        self.assertIsInstance(result, str)

if __name__ == '__main__':
    unittest.main()
