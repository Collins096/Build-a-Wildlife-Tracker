# 🐾 JavaScript Object Manipulation Practice

This project demonstrates basic operations on JavaScript objects, including accessing properties, updating values, adding new properties, and deleting existing ones.

---

## 📌 Objects Used

```js
const tiger = {
  species: "Tiger",
  age: 5,
  isEndangered: true
};

const elephant = {
  species: "Elephant",
  age: 10,
  isEndangered: true
};
```

---

## ⚙️ Functions Explained

### 1. Get Species

Returns the species of an animal.

```js
const getSpecies = (animal) => {
  return animal.species;
};
```

---

### 2. Get Age

Returns the age of an animal.

```js
const getAge = (animal) => {
  return animal.age;
};
```

---

### 3. Add Habitat

Adds a new property `habitat` to the object.

```js
const addHabitat = (animal, habitat) => {
  animal.habitat = habitat;
  return animal;
};
```

⚠️ This modifies the original object.

---

### 4. Update Age

Updates the `age` property.

```js
const updateAge = (animal, newAge) => {
  animal.age = newAge;
  return animal;
};
```

---

### 5. Remove Endangered Status

Deletes the `isEndangered` property.

```js
const removeEndangeredStatus = (animal) => {
  delete animal.isEndangered;
  return animal;
};
```

---

### 6. Check if Habitat Exists

Checks if the object has a `habitat` property.

```js
const hasHabitat = (animal) => {
  return animal.hasOwnProperty("habitat");
};
```

---

### 7. Get Property Dynamically

Accesses a property using bracket notation.

```js
const getProperty = (animal, propertyName) => {
  return animal[propertyName];
};
```

---

## 🧪 Example Outputs

```js
console.log(getSpecies(tiger)); // Tiger
console.log(getAge(tiger)); // 5

console.log(addHabitat(tiger, "Rainforest"));
// { species: 'Tiger', age: 5, isEndangered: true, habitat: 'Rainforest' }

console.log(updateAge(elephant, 12));
// { species: 'Elephant', age: 12, isEndangered: true }

console.log(removeEndangeredStatus(tiger));
// { species: 'Tiger', age: 5, habitat: 'Rainforest' }

console.log(hasHabitat(tiger)); // true
console.log(hasHabitat(elephant)); // false

console.log(getProperty(tiger, "species")); // Tiger
console.log(getProperty(elephant, "age")); // 12
```

---

## 🧠 Key Concepts Learned

* Accessing object properties (dot notation & bracket notation)
* Modifying object properties
* Adding new properties
* Deleting properties
* Checking property existence
* Passing objects by reference

---

## 🚀 How to Run

1. Copy the code into a `.js` file
2. Run using Node.js:

```bash
node filename.js
```

---

## 📂 Use Case

This is a beginner-friendly exercise for understanding how JavaScript objects work, especially useful for:

* Web development beginners
* JavaScript fundamentals practice
* Coding interview preparation

---

## ✨ Author

Collins Mwangi
Software Engineering Graduate
