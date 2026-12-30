# Lesson: 48: Report Card Formatter

Cheat concern: medium

## Estimated time

~45 minutes

## Goal

Write a C# program that works out the average of three grades and writes a formatted report card to a file.

## Concepts

Parsing numbers, an average that keeps its decimals, the F2 number format, string interpolation, string.Join(), and writing a file.

## Instructions (step by step)

Lesson: Report Card Formatter. The student writes a C# program that works out the average of three grades and writes a formatted report card to a file.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Ask. The student asks for a student name and three grades. A loop with an array is good practice, three variables are fine too. Use a made-up name. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Average. Recap from assignment 24: dividing two ints drops the decimals. The student makes one side a decimal or a double.
4. Two decimals. New idea: a colon and F2 inside the braces shows a number with two decimals and rounds it. Show the distance example. It changes only how the number looks.
5. Write the file. The student writes the three lines from the assignment to a file and also shows them on the screen or says that the file was saved.
6. Test it. Have the student open the file and check the example: 89, 92 and 78 give 86.33.
7. Explain it. Ask the student, in their own words, why the division has to keep its decimals, and what F2 does.

Common mistakes: dividing by 3 with whole numbers so 86.33 becomes 86.00, only writing the last line because each write replaces the file, rounding before adding up, forgetting the $ in front of the text, missing commas between the grades.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Communication**: Format the report so that a parent could read it without help. (the skill: Exchange ideas clearly and purposefully across oral, written, and digital modes for a given audience.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Read name and grades**
   Student must show: The program reads a name and three grades as numbers.
3. **Work out the average**
   Student must show: The average keeps its decimals.
4. **Write the report**
   Student must show: The file has the name, the three grades with commas, and the average with two decimals.
5. **Check the file**
   Student must show: The student opened the file, and the example grades give the average from the assignment.
6. **Explain it**
   Student must show: The student explains in their own words why the division has to keep its decimals, and what F2 does.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 10

- After checkpoint 1: "Checkpoint 1 of 6 done · about 40 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 30 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 25 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 10 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Two decimals

```csharp
double miles = 26.21875;
Console.WriteLine($"Distance: {miles:F2}");
Console.WriteLine($"Distance: {miles:F1}");
```

### Joining numbers

```csharp
int[] floors = { 2, 5, 9 };
Console.WriteLine($"Stops: {string.Join(", ", floors)}");
```

### Several lines in one file

```csharp
string[] lines = { "Lost and found", "Item: scarf" };
File.WriteAllLines("found.txt", lines);
Console.WriteLine(File.ReadAllText("found.txt"));
```

### Keeping the decimals

```csharp
int cookies = 11;
Console.WriteLine(cookies / 4);
Console.WriteLine(cookies / 4.0);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
