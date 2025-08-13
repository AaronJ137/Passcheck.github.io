import re

def check_password_strength(password):
    score = 0
    feedback = []

    # Check length
    if len(password) >= 8:
        score += 1
    else:
        feedback.append("Password should be at least 8 characters long.")

    # Check uppercase
    if re.search(r'[A-Z]', password):
        score += 1
    else:
        feedback.append("Add at least one uppercase letter.")

    # Check lowercase
    if re.search(r'[a-z]', password):
        score += 1
    else:
        feedback.append("Add at least one lowercase letter.")

    # Check digits
    if re.search(r'\d', password):
        score += 1
    else:
        feedback.append("Add at least one number.")

    # Check special characters
    if re.search(r'[!@#$%^&*(),.?":{}|<>]', password):
        score += 1
    else:
        feedback.append("Add at least one special character.")

    # Give strength level
    if score == 5:
        strength = "Very Strong"
    elif score == 4:
        strength = "Strong"
    elif score == 3:
        strength = "Medium"
    else:
        strength = "Weak"

    return strength, feedback

if __name__ == "__main__":
    pwd = input("Enter a password to check: ")
    strength, suggestions = check_password_strength(pwd)
    print(f"Password Strength: {strength}")
    if suggestions:
        print("Suggestions:")
        for s in suggestions:
            print(f"- {s}")

