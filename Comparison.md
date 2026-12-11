# Week 4: XML vs JSON comparison

Team members: _Nay linn_6736575______________ , __Kaung Naing Khant 6736520_____________ , ______________________

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: _<patient id="P-101" status="critical">__
- JSON: _{
  "id": "P-101",
  "status": "critical"
  }__

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: <allergies>
        <allergy>penicillin</allergy>
        <allergy>latex</allergy>
      </allergies>
- JSON: "allergies": ["penicillin", "latex"]

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: __912__ characters
- patients.json: __937__ characters
- patients.json minified: _584__ characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

___

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

JSON allows the ampersand (&) directly without escaping it. Double quotes, backslashes and control characters such as newlines must be escaped inside JSON strings.

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| --- | --- | --- |
| Partner A | `clinic.patients[0].contact.preferredLanguage` | Thai |
| Partner B | `clinic.patients[1].contact.preferredLanguage` | English |

## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

We would choose JSON for modern web applications and APIs because it is lightweight and easy to process with JavaScript. We would choose XML for systems that require structured documents, schema validation or compatibility with existing XML-based systems.
