# FieldFlow

**Production-ready Flutter forms with validation, field state, async checks, and reusable inputs.**

FieldFlow helps you build smarter Flutter forms with less boilerplate — while keeping full control over validation, errors, async checks, and field state.

---

## ✨ Features

- ✅ Simple and clean form API
- ✅ Built-in validators
- ✅ Field state tracking
  - `touched`
  - `dirty`
  - `valid`
  - `invalid`
  - `pending`
- ✅ Async validation support
- ✅ Server-side error handling
- ✅ Reusable form field widgets
- ✅ Form submission helpers
- ✅ Minimal boilerplate
- ✅ Works with any Flutter architecture

---

## 🚀 Why FieldFlow?

Flutter forms often become repetitive and hard to manage when you need:

- validation
- field-level errors
- async checks
- loading states
- server-side errors
- clean submit flows

FieldFlow gives you a **lightweight form engine** that keeps your code clean and production-ready.

---

## 📦 Installation

Add `fieldflow` to your `pubspec.yaml`:

```yaml
dependencies:
  fieldflow: ^0.0.1
```

Then run:

```bash
flutter pub get
```

---

## 🔥 Quick Start

### 1) Create a form controller

```dart
final form = FieldFlowController({
  'email': FieldController<String>(
    validators: [
      FlowValidators.required(),
      FlowValidators.email(),
    ],
    asyncValidator: FlowAsyncValidators.emailAvailable(
      (email) async => email != 'taken@gmail.com',
    ),
  ),
  'password': FieldController<String>(
    validators: [
      FlowValidators.required(),
      FlowValidators.minLength(8),
    ],
  ),
});
```

---

### 2) Use FieldFlow widgets

```dart
Column(
  children: [
    FieldFlowTextField(
      name: 'email',
      form: form,
      label: 'Email',
      hintText: 'Enter your email',
    ),
    const SizedBox(height: 16),
    FieldFlowPasswordField(
      name: 'password',
      form: form,
      label: 'Password',
      hintText: 'Enter your password',
    ),
    const SizedBox(height: 24),
    ElevatedButton(
      onPressed: () async {
        await form.submit(
          onValid: (values) async {
            debugPrint(values.toString());
          },
        );
      },
      child: const Text('Submit'),
    ),
  ],
)
```

---

# 🧠 Core Concepts

FieldFlow is built around **three simple layers**:

### 1. Field Controllers
Each field manages:
- value
- validation
- errors
- touched state
- dirty state
- async loading state

### 2. Form Controller
The form manages:
- all fields
- validation flow
- form values
- submit handling
- server errors

### 3. Widgets
Widgets connect your UI to the form engine with minimal setup.

---

# 📘 Basic Usage

## Create a field

```dart
final emailField = FieldController<String>(
  validators: [
    FlowValidators.required(),
    FlowValidators.email(),
  ],
);
```

---

## Create a form

```dart
final form = FieldFlowController({
  'email': FieldController<String>(
    validators: [
      FlowValidators.required(),
      FlowValidators.email(),
    ],
  ),
  'password': FieldController<String>(
    validators: [
      FlowValidators.required(),
      FlowValidators.minLength(8),
    ],
  ),
});
```

---

## Access field state

```dart
form.field<String>('email').value
form.field<String>('email').error
form.field<String>('email').isValid
form.field<String>('email').isDirty
form.field<String>('email').isTouched
form.field<String>('email').isPending
```

---

# ✅ Built-in Validators

FieldFlow comes with a clean validator API.

## Example

```dart
FlowValidators.required()
FlowValidators.email()
FlowValidators.minLength(8)
FlowValidators.maxLength(20)
FlowValidators.regex(RegExp(r'^[0-9]+$'))
FlowValidators.password()
```

---

## Compose validators

```dart
final validator = FlowValidators.compose([
  FlowValidators.required(),
  FlowValidators.email(),
]);
```

---

# ⏳ Async Validation

FieldFlow supports async validators for real-world checks like:

- email already exists
- username already taken
- referral code validation

## Example

```dart
final emailField = FieldController<String>(
  validators: [
    FlowValidators.required(),
    FlowValidators.email(),
  ],
  asyncValidator: FlowAsyncValidators.emailAvailable(
    (email) async {
      return email != 'taken@gmail.com';
    },
  ),
);
```

When async validation is running:

```dart
form.field<String>('email').isPending
```

---

# ⚠️ Server-side Errors

Easily inject backend validation errors into the form.

## Example

```dart
form.setServerErrors({
  'email': 'Email already exists',
  'password': 'Password is too weak',
});
```

This is especially useful for:
- login forms
- signup flows
- KYC forms
- API-driven validation

---

# 📤 Submit Forms

FieldFlow includes a simple submit helper.

## Example

```dart
await form.submit(
  onValid: (values) async {
    debugPrint(values.toString());
  },
  onInvalid: () {
    debugPrint('Form is invalid');
  },
);
```

---

# 🔄 Reset Form

Reset all fields back to their initial state.

```dart
form.reset();
```

---

# 🧩 Included Widgets

FieldFlow includes reusable widgets to speed up form building.

## Available in current version

- `FieldFlowTextField`
- `FieldFlowPasswordField`

## Example

```dart
FieldFlowTextField(
  name: 'email',
  form: form,
  label: 'Email',
  hintText: 'Enter your email',
)
```

```dart
FieldFlowPasswordField(
  name: 'password',
  form: form,
  label: 'Password',
  hintText: 'Enter your password',
)
```

---

# 🏗️ Architecture Friendly

FieldFlow is designed to stay lightweight and flexible.

You can use it with:

- Provider
- Riverpod
- Bloc
- Cubit
- GetX
- Vanilla Flutter

FieldFlow does **not** force a specific state management approach.

---

# 📌 Roadmap

## Current
- [x] Field controller
- [x] Form controller
- [x] Built-in validators
- [x] Async validation
- [x] Server-side errors
- [x] Text/password fields

## Planned
- [ ] Cross-field validation
- [ ] Focus-first-invalid support
- [ ] OTP field
- [ ] Phone field
- [ ] Dropdown field
- [ ] Debounced async validation
- [ ] India-first validators
  - [ ] PAN
  - [ ] Aadhaar (format only)
  - [ ] UPI ID
  - [ ] IFSC
  - [ ] GSTIN

---

# 🤝 Contributing

Contributions, issues, and feature requests are welcome.

If you’d like to improve FieldFlow, feel free to open an issue or submit a PR.

---

# 📄 License

This project is licensed under the MIT License.

---

# 💙 Support

If you find this package useful, consider giving it a ⭐ on GitHub.

FieldFlow is built to make Flutter forms cleaner, faster, and easier to maintain.
