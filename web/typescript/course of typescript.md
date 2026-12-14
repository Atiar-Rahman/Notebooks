👍 আমরা TypeScript-এর একটি Beginner to Advanced Complete Course করব, যাতে তুমি ধাপে ধাপে শিখে React ও Next.js প্রজেক্টে সহজে TypeScript ব্যবহার করতে পারো। একদম Beginner level থেকে শুরু করব, কোনো গুরুত্বপূর্ণ topic বাদ দেব না। প্রতিটি lesson-এ থাকবে theory, code, explanation, practice task এবং project implementation।

# Complete TypeScript Course: Beginner to Advanced

![TypeScript Basic](https://images.openai.com/static-rsc-4/tRGaggioajt6Lk4bfMW0pLLjhnhhfsP6rmaZVw4S5OrOukjORYaDvM1EYOqsNsOFYR7KhM-ESbiZuCb_Rk1OvFvlerRYzk80pdmG8fpyNdEkoIENLzwrcNv3_PHTX63TUuGwU2aSJnvlDS75LeeBkgBxT8wTD_0ugH3Ytjg6eyQ?purpose=inline)

[daotao.ai](https://daotao.ai/courses/typescript-basic/?utm_source=chatgpt.com)

Beginner to Advanced

শূন্য থেকে শুরু

React + Next.js

বাস্তব প্রজেক্টে প্রয়োগ

20 Milestones

Lesson-wise learning

Final Projects

Production-oriented code

## Course roadmap

প্রতিটি Milestone শেষ করে পরেরটিতে যাবে।

01M01 — TypeScript FundamentalsM01.01–M01.12Environment setup, compiler, types, variables, inference, functions ও basic debugging.শুরু করার জন্য এই Milestone-টি বেছে নাও।Start M01.01

02M02 — JavaScript PrerequisitesM02.01–M02.12

03M03 — Core Types Deep DiveM03.01–M03.14

04M04 — Functions in TypeScriptM04.01–M04.12

05M05 — Objects, Type Aliases & InterfacesM05.01–M05.14

06M06 — Union, Intersection & NarrowingM06.01–M06.14

07M07 — Arrays, Tuples & CollectionsM07.01–M07.10

08M08 — Generics Deep DiveM08.01–M08.14

09M09 — Advanced Type SystemM09.01–M09.16

10M10 — Classes & OOPM10.01–M10.12

11M11 — Modules & Project StructureM11.01–M11.10

12M12 — Error Handling & Async TypeScriptM12.01–M12.12

13M13 — TypeScript ConfigurationM13.01–M13.12

14M14 — DOM & Browser TypeScriptM14.01–M14.10

15M15 — React + TypeScript FundamentalsM15.01–M15.16

16M16 — React Advanced PatternsM16.01–M16.16

17M17 — API, Forms & State ManagementM17.01–M17.14

18M18 — Next.js + TypeScriptM18.01–M18.16

19M19 — Production & TestingM19.01–M19.12

20M20 — Real-World ProjectsM20.01–M20.10

## প্রতিটি lesson যেভাবে শিখবে

প্রতিটি lesson-এ থাকবে:

1. Concept: বিষয়টি কী এবং কেন প্রয়োজন।
    
2. Syntax: সঠিক নিয়ম ও syntax।
    
3. Code examples: runnable code এবং line-by-line explanation।
    
4. Common mistakes: beginners সাধারণত কোথায় ভুল করে।
    
5. Practice tasks: নিজে code লিখে অনুশীলন।
    
6. Solutions: আগে নিজে চেষ্টা করবে, তারপর solution দেখবে।
    
7. React/Next.js connection: প্রাসঙ্গিক হলে বাস্তব component-এ ব্যবহার।
    

## M01.01 — Introduction to TypeScript

চলো প্রথম lesson-এর মূল ধারণা বুঝে নিই।

### 1. TypeScript কী?

TypeScript হলো JavaScript-এর একটি superset, যেখানে type system যোগ করা হয়েছে। এটি compile/check করার সময় অনেক ভুল ধরতে সাহায্য করে।

JavaScript

```
function add(a, b) {
  return a + b;
}

add(10, "20"); // ফলাফল "1020"
```

TypeScript

```
function add(a: number, b: number): number {
  return a + b;
}

add(10, 20);    // 30
add(10, "20");  // Type error
```

এখানে:

- `a: number` অর্থ `a`-এর type number।
    
- `b: number` অর্থ `b`-এর type number।
    
- `: number` (function-এর `)` -এর পরে) বোঝায় function-এর return type number।
    
- `add(10, "20")` দিলে TypeScript editor/compiler ভুল দেখাবে।
    

মনে রাখবে: TypeScript-এর type checking মূলত development ও compilation-এর সময় হয়। Type annotation সাধারণত compiled JavaScript-এ থাকে না, এবং runtime-এ নিজে থেকে data validate করে না।

### 2. TypeScript কেন React ও Next.js-এ কাজে লাগে?

```
type UserProps = {
  name: string;
  age: number;
};

function UserCard({ name, age }: UserProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
    </div>
  );
}

export default function App() {
  return <UserCard name="Atiar" age={25} />;
}
```

এই component-এ:

- `UserProps` component-এর props-এর structure নির্ধারণ করে।
    
- `name` অবশ্যই string হতে হবে।
    
- `age` অবশ্যই number হতে হবে।
    
- `name={123}` দিলে TypeScript type error দেখাবে।
    

React-এ props, state, event handler, API response এবং custom hook-এর type নির্ধারণ করতে এই ধারণাগুলো নিয়মিত কাজে লাগবে।

### 3. প্রথম lesson-এর practice

Question 1: TypeScript-এর প্রধান সুবিধা কোনটি?

JavaScript-কে সম্পূর্ণ বাদ দেয়

Type-related ভুল আগে ধরতে সাহায্য করে

Database নিজে তৈরি করে

Question 2: কোনটি সঠিক TypeScript parameter declaration?

`function greet(name: string)`

`function greet(string: name)`

`function greet(name = string)`

Question 3: `age: number` কী বোঝায়?

age একটি function

age-এর type number

age সব ধরনের value নিতে পারে

Check Answers

## কীভাবে শুরু করবে?

আমার পরামর্শ, JavaScript-এর মৌলিক ধারণা জানা থাকলে সরাসরি M01.01 থেকে শুরু করো। JavaScript-এ functions, arrays, objects এবং modules দুর্বল হলে M02-তে সেগুলো ঝালিয়ে নেবে। React ও Next.js-এর advanced অংশে যাওয়ার আগে core TypeScript ভালোভাবে আয়ত্ত করবে।

পরবর্তী lesson হবে M01.02 — TypeScript Installation, Node.js, `tsc`, `tsx` এবং প্রথম TypeScript project setup, Ubuntu/Linux-এ runnable commands-সহ।

---
# M01.02 — TypeScript Installation & First Project Setup

এই lesson-এ আমরা Ubuntu/Linux-এ TypeScript install করে প্রথম project তৈরি করব। পাশাপাশি `Node.js`, `npm`, `tsc` এবং `tsx` কী, কখন কোনটি ব্যবহার করতে হয়, সেটাও শিখব।

Environment setup

Node.js, npm ও TypeScript

First project

Folder, tsconfig.json ও main.ts

Run & compile

tsc, tsx ও JavaScript output

## 1. প্রথমে ধারণাগুলো বুঝে নাও

| Tool                      | কাজ                                                           |
| ------------------------- | ------------------------------------------------------------- |
| Node.js                   | Browser-এর বাইরে JavaScript চালায়                             |
| npm                       | JavaScript/TypeScript project-এর package install ও manage করে |
| TypeScript (`typescript`) | JavaScript code-এ type checking ও compilation সুবিধা দেয়      |
| `tsc`                     | TypeScript compiler; type-check ও JavaScript output তৈরি করে  |
| `tsx`                     | TypeScript file সরাসরি execute করার সুবিধাজনক tool            |

সহজভাবে:

main.ts

তোমার TypeScript code

tsc

Check + compile

tsx

Run TypeScript

React ও Next.js-এর জন্যও এই ভিত্তিগুলো কাজে লাগবে। তবে Next.js সাধারণত নিজের build tooling দিয়ে TypeScript handle করে; প্রতিটি `.tsx` file আলাদাভাবে `tsc` দিয়ে চালাতে হয় না।

## 2. Node.js ও npm আছে কি না পরীক্ষা করো

Ubuntu Terminal খুলে চালাও:

```
node --version
npm --version
```

উদাহরণস্বরূপ output:

```
v22.x.x
10.x.x
```

এগুলো শুধু উদাহরণ। তোমার computer-এ version আলাদা হতে পারে।

- দুটি command-ই version দেখালে পরের ধাপে যাও।
- `command not found` দেখালে Node.js install করতে হবে।

তোমার আগে Node.js 22 ব্যবহার করার আগ্রহ ছিল। তাই React/Next.js শেখার জন্য Node.js 22 LTS একটি উপযুক্ত baseline, তবে project-এর requirements অনুযায়ী supported Node.js version বেছে নেবে।

## 3. Node.js 22 install করা (যদি প্রয়োজন হয়)

Node.js আগে থেকেই কাজ করলে এই ধাপ skip করতে পারো। Linux-এ version management-এর জন্য `nvm` ব্যবহার করা সুবিধাজনক; এতে একাধিক Node.js version switch করা যায়।&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.npmjs.com\&sz=32)

npm Docs+1



Terminal-এ চালাও:

```
sudo apt update
sudo apt install -y curl
```

এরপর `nvm` install করো:

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Terminal-এর Bash configuration reload করো:

```
source ~/.bashrc
```

এবার Node.js 22 install করো:

```
nvm install 22
nvm use 22
nvm alias default 22
```

Verify করো:

```
node -v
npm -v
nvm current
```

`node -v`-এর output `v22.x.x` দিয়ে শুরু হলে Node.js 22 active আছে।

> গুরুত্বপূর্ণ: `nvm` সাধারণত user-level installation করে। এই পদ্ধতিতে `npm install -g` করার জন্য অকারণে `sudo` ব্যবহার কোরো না।

## 4. প্রথম TypeScript project তৈরি করো

আমরা `typescript-course` নামে project তৈরি করব।

Terminal-এ প্রতিটি command ধারাবাহিকভাবে চালাও:

```
mkdir typescript-course
cd typescript-course

npm init -y

npm install -D typescript tsx @types/node
```

এখানে তিনটি development dependency install হয়েছে:

- `typescript` — compiler ও type checker।
- `tsx` — `.ts` file চালানোর tool।
- `@types/node` — Node.js-এর built-in API-গুলোর TypeScript type definitions।

এখন TypeScript-এর version check করো:

```
npx tsc --version
npx tsx --version
```

`npx` local project-এর installed package executable চালাতে সাহায্য করে।

## 5. Project folder structure তৈরি করো

এই command-গুলো চালাও:

```
mkdir src
touch src/main.ts
touch tsconfig.json
```

এখন folder structure হবে:

typescript-course/

package.json

tsconfig.json

src/

main.ts

node_modules/ — installed packages

`src/`-এ আমাদের source code থাকবে। TypeScript compile করলে JavaScript code `dist/` folder-এ তৈরি করব।

## 6. `main.ts`-এ প্রথম code লেখো

`src/main.ts` ফাইলটি VS Code-এ খোলো এবং নিচের code লেখো:

```

const studentName: string = "Atiar";
const age: number = 25;
const isLearningTypeScript: boolean = true;

function introduce(name: string, studentAge: number): string {
  return `My name is ${name} and I am ${studentAge} years old.`;
}

console.log(introduce(studentName, age));
console.log("Learning TypeScript:", isLearningTypeScript);

```

এখানে তুমি শিখলে:

| Code                 | অর্থ                    |
| -------------------- | ----------------------- |
| `: string`           | String value            |
| `: number`           | Numeric value           |
| `: boolean`          | `true` অথবা `false`     |
| `: string` after `)` | Function-এর return type |
| `console.log()`      | Terminal-এ output দেখায় |

এগুলো এখনই মুখস্থ করার দরকার নেই। আমরা পরের lessons-এ প্রতিটি topic বিস্তারিত শিখব।

## 7. `tsconfig.json` configure করো

`tsconfig.json` ফাইলে নিচের configuration রাখো:

```

{
  "compilerOptions": {
    "target": "ES2022",
    "module": "CommonJS",
    "moduleResolution": "Node",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist"]
}

```

এই ফাইলটি compiler-কে জানায় কীভাবে project-এর TypeScript code পরীক্ষা ও compile করতে হবে।&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.typescriptlang.org\&sz=32)

What is a tsconfig.json+1



কয়েকটি গুরুত্বপূর্ণ option:

- `target`: কোন JavaScript language version-এ output তৈরি হবে।
- `module`: generated JavaScript-এ কোন module system ব্যবহার হবে।
- `rootDir`: source files কোথায় থাকবে।
- `outDir`: compiled files কোথায় যাবে।
- `strict: true`: আরও শক্তিশালী type checking চালু করে।
- `include`: কোন source files compile করতে হবে।

এই configuration-টি আমাদের beginner Node.js project-এর জন্য। React ও Next.js project-এর configuration আলাদা হতে পারে।

## 8. `tsc` ও `tsx` দিয়ে code চালানো

এখন সবচেয়ে গুরুত্বপূর্ণ অংশ। দুটি পদ্ধতিতেই তোমার code চালিয়ে দেখব।

### পদ্ধতি A — `tsx` দিয়ে সরাসরি run

```
npx tsx src/main.ts
```

Expected output:

```
My name is Atiar and I am 25 years old.
Learning TypeScript: true
```

এখানে আলাদা করে `main.js` তৈরি করতে হয়নি। `tsx` TypeScript code execute করার ব্যবস্থা করেছে।&#x20;

[image](https://www.google.com/s2/favicons?domain=https://nodejs.org\&sz=32)

Node.js v26.12.1 Documentation



### পদ্ধতি B — `tsc` দিয়ে compile করে run

প্রথমে compile করো:

```
npx tsc
```

তারপর JavaScript file চালাও:

```
node dist/main.js
```

Compile হওয়ার পর structure হবে:

`src/main.ts`

Source

npx tsc

`dist/main.js`

Compiled JavaScript

node dist/main.js

Terminal output

`tsc` compile করার সময় type error পেলে সাধারণত compilation fail করবে। `tsc`-এর command-line behavior সম্পর্কে বিস্তারিত রয়েছে [official TypeScript documentation](https://www.typescriptlang.org/docs/handbook/compiler-options.html?utm_source=chatgpt.com)-এ।

## 9. Professional workflow: `package.json` scripts

প্রতিবার লম্বা command না লিখে project scripts ব্যবহার করব।

Terminal-এ চালাও:

```
npm pkg set 'scripts.dev=tsx watch src/main.ts'
npm pkg set 'scripts.build=tsc'
npm pkg set 'scripts.start=node dist/main.js'
npm pkg set 'scripts.typecheck=tsc --noEmit'
```

এবার চারটি command ব্যবহার করতে পারবে:

Development

```
npm run dev
```

File পরিবর্তন করলে আবার run করবে।

Type check

```
npm run typecheck
```

Type error পরীক্ষা করবে; JavaScript output তৈরি করবে না।

Build

```
npm run build
```

TypeScript compile করে dist/ তৈরি করবে।

Run compiled code

```
npm start
```

dist/main.js চালাবে। আগে build করতে হবে।

## 10. TypeScript error নিজে পরীক্ষা করো

`src/main.ts`-এ এই ভুলটি ইচ্ছাকৃতভাবে করো:

```
const age: number = "25";
```

এবার চালাও:

```
npm run typecheck
```

TypeScript এমন একটি error দেখাবে, যার অর্থ string value-কে number variable-এ assign করা যায় না।

ঠিক code হবে:

```
const age: number = 25;
```

এটাই TypeScript-এর বড় সুবিধা: code run করার আগেই অনেক ভুল শনাক্ত করা যায়।

একটি গুরুত্বপূর্ণ পার্থক্য: `tsx` code execute করলেও এটি নিজে থেকে পূর্ণ type checking করে না। তাই development-এ `npm run dev`-এর পাশাপাশি `npm run typecheck` চালানোর অভ্যাস করো।

## 11. Lesson completion checklist

## M01.02 Progress

## 0/8

Node.js ও npm version check করেছি

typescript-course project তৈরি করেছি

typescript, tsx ও @types/node install করেছি

src/main.ts-এ প্রথম TypeScript code লিখেছি

tsconfig.json configure করেছি

tsx দিয়ে code চালিয়েছি

tsc দিয়ে JavaScript compile করেছি

ইচ্ছাকৃত type error দিয়ে type checking পরীক্ষা করেছি

## 12. Practice task

এখন নিজে একটি ছোট program তৈরি করো:

1. `studentName` নামে string variable তৈরি করবে।
2. `age` নামে number variable তৈরি করবে।
3. `isEnrolled` নামে boolean variable তৈরি করবে।
4. `getStudentInfo()` নামে function লিখবে, যা student-এর নাম ও বয়স নেবে এবং একটি string return করবে।
5. `npm run typecheck` ও `npm run dev` দিয়ে পরীক্ষা করবে।

পরবর্তী lesson — M01.03: TypeScript Variables, Type Annotations ও Type Inference Deep Dive।

সেখানে শিখব `let`, `const`, `string`, `number`, `boolean`, automatic type inference এবং variable-এর ভুল type কীভাবে ধরতে হয়।

---
# M01.03 — TypeScript Variables, Type Annotations ও Type Inference Deep Dive

এই lesson-এ আমরা একদম basic থেকে শিখব কীভাবে variable তৈরি করতে হয়, type নির্ধারণ করতে হয়, TypeScript কীভাবে নিজে থেকে type বুঝে নেয় এবং ভুল type দিলে কীভাবে error ধরতে হয়। React ও Next.js-এ এগুলো প্রতিদিন কাজে লাগবে।

## Lesson roadmap

- Part 1: `let`, `const` ও `var`
- Part 2: Type annotations
- Part 3: Type inference
- Part 4: `string`, `number`, `boolean`
- Part 5: Mutable ও immutable variables
- Part 6: Type errors ও debugging
- Part 7: React/Next.js practical examples
- Part 8: Practice tasks ও quiz

## Part 1 — Variable কী?

Variable হলো একটি নামযুক্ত জায়গা, যেখানে কোনো value রাখা যায়।

```
let studentName = "Atiar";
let age = 25;

console.log(studentName);
console.log(age);
```

Output:

```
Atiar
25
```

এখানে `studentName` ও `age` হলো variable-এর নাম, আর `"Atiar"` ও `25` হলো তাদের value।

## Part 2 — `let`, `const` ও `var`

JavaScript এবং TypeScript-এ variable declare করার জন্য এই তিনটি keyword দেখা যায়।

`let` — value পরিবর্তন করা যায়

```
let age = 25;
age = 26;

console.log(age); // 26
```

যখন একই variable-এ পরবর্তীতে নতুন value assign করতে হবে।

`const` — পুনরায় assign করা যায় না

```
const country = "Bangladesh";

// country = "India"; // Error
```

Default হিসেবে `const` ব্যবহার করো, যদি variable-টিকে নতুন value assign করতে না হয়।

`var` — পুরোনো পদ্ধতি

```
var score = 80;
var score = 90;

console.log(score); // 90
```

Function-scoped এবং পুনরায় declare করা যায়। আধুনিক code-এ সাধারণত `let` ও `const` পছন্দ করা হয়।

### `let` বনাম `const`: গুরুত্বপূর্ণ পার্থক্য

```
let score = 80;
score = 90; // Valid

const total = 100;
// total = 200; // Error
```

`const` মানে value সবসময় পরিবর্তন-অযোগ্য নয়। এর মানে হলো variable-টিকে নতুন করে অন্য value-তে assign করা যাবে না।

উদাহরণ:

```
const user = {
  name: "Atiar",
  age: 25,
};

user.age = 26; // Valid
// user = { name: "Rahim", age: 20 }; // Error
```

Object-এর property পরিবর্তন করা যায়, কিন্তু `user` variable-টিকে অন্য object-এ reassign করা যায় না।

## Part 3 — Type Annotation কী?

Type annotation হলো variable, parameter বা return value-এর type স্পষ্টভাবে লিখে দেওয়া।

Syntax:

```
let variableName: type = value;
```

উদাহরণ:

```
let name: string = "Atiar";
let age: number = 25;
let isStudent: boolean = true;
```

এখানে colon (`:`)-এর পরে type লেখা হয়েছে।

| Type      | Value-এর উদাহরণ      |
| --------- | -------------------- |
| `string`  | `"Atiar"`, `"Hello"` |
| `number`  | `10`, `3.14`, `-5`   |
| `boolean` | `true`, `false`      |

TypeScript-এর type system সম্পর্কে আরও জানতে পারো [Everyday Types — Official Documentation](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html?utm_source=chatgpt.com) থেকে।

### ভুল type দিলে কী হয়?

```
let age: number = 25;

age = 30;       // Valid
age = "thirty"; // Type error
```

কারণ `age`-এর type `number` নির্ধারণ করা হয়েছে। তাই সেখানে string assign করা যাবে না।

Practice: `src/main.ts`-এ উপরের code লিখে `npm run typecheck` চালাও। Error message পড়ে বোঝার চেষ্টা করো কেন string গ্রহণ করছে না।

## Part 4 — Type Inference কী?

Type inference হলো TypeScript-এর নিজে থেকে কোনো value দেখে তার type অনুমান করার পদ্ধতি।

```
let userName = "Atiar";
let age = 25;
let isActive = true;
```

এখানে আমরা type লিখিনি। তারপরও TypeScript বুঝে নেয়:

- `userName` হলো `string`
- `age` হলো `number`
- `isActive` হলো `boolean`

কারণ initial value থেকেই type অনুমান করা সম্ভব।

### Annotation বনাম inference

Type annotation

```
let age: number = 25;
```

তুমি সরাসরি type বলে দিয়েছ।

Type inference

```
let age = 25;
```

TypeScript নিজেই number type নির্ধারণ করেছে।

দুটি ক্ষেত্রেই `age`-এর type `number`।

### কখন annotation লিখবে?

```
const productName = "Laptop";
const price = 50000;
```

এখানে inference যথেষ্ট।

কিন্তু function-এর parameter-এর ক্ষেত্রে type লেখা জরুরি হতে পারে:

```
function calculatePrice(price: number, quantity: number) {
  return price * quantity;
}
```

TypeScript parameter-এর type না জানলে অনেক ক্ষেত্রে `noImplicitAny`-এর কারণে error দেবে। Return type সাধারণত inference দিয়ে বোঝা সম্ভব:

```
function add(a: number, b: number) {
  return a + b;
}
```

এখানে TypeScript return type `number` অনুমান করতে পারে।

## Part 5 — `let` ও `const`-এর type inference-এর পার্থক্য

এটি একটু advanced কিন্তু গুরুত্বপূর্ণ।

```
let status = "pending";
status = "completed"; // Valid
```

এখানে `status`-এর type হলো `string`, তাই অন্য string assign করা যায়।

কিন্তু:

```
const status = "pending";
```

এখানে TypeScript সাধারণত type-টিকে নির্দিষ্ট literal `"pending"` হিসেবে ধরে, কারণ `const` variable-টি পুনরায় assign করা যাবে না।

একটি উদাহরণ:

```
const status = "pending";

function printStatus(value: "pending" | "completed") {
  console.log(value);
}

printStatus(status); // Valid
```

Literal type দিয়ে নির্দিষ্ট অনুমোদিত value-গুলোর মধ্যে সীমাবদ্ধ রাখা যায়। আমরা M06-এ এটি আরও গভীরভাবে শিখব।

## Part 6 — Block scope ও variable

`let` এবং `const` block-scoped। অর্থাৎ `{}`-এর ভেতরে declare করা variable বাইরে ব্যবহার করা যায় না।

```
if (true) {
  let message = "Hello";
  const score = 100;

  console.log(message); // Hello
}

// console.log(message); // Error
// console.log(score);   // Error
```

এটি React component-এও গুরুত্বপূর্ণ, কারণ function ও block-এর ভেতরে variable-এর scope আলাদা হতে পারে।

## Part 7 — React ও Next.js-এ বাস্তব ব্যবহার

React component-এ TypeScript variables এভাবে ব্যবহার করতে পারো:

```
type ProductProps = {
  name: string;
  price: number;
};

function ProductCard({ name, price }: ProductProps) {
  const formattedPrice = `${price} BDT`;

  return (
    <article>
      <h2>{name}</h2>
      <p>{formattedPrice}</p>
    </article>
  );
}

export default function App() {
  return <ProductCard name="Keyboard" price={1500} />;
}
```

এখানে:

- `name` হলো string।
- `price` হলো number।
- `formattedPrice` হলো string; TypeScript নিজেই inference করেছে।
- `ProductProps` নিশ্চিত করে যে component-এ সঠিক type-এর props পাঠানো হচ্ছে।

Next.js-এও একই নিয়ম প্রযোজ্য—বিশেষ করে Server Components, Client Components, props এবং API data-এর ক্ষেত্রে।

### React state-এ একটি গুরুত্বপূর্ণ বিষয়

```
const [count, setCount] = useState(0);
```

এখানে TypeScript সাধারণত initial value `0` থেকে `count`-এর type `number` অনুমান করে। `setCount("hello")` দিলে type error হবে।

`count`-এর মতো পরিবর্তনশীল UI data-এর জন্য `let` নয়, React state ব্যবহার করতে হয়। Component render-এর মধ্যে `let` variable পরিবর্তন করলে React স্বয়ংক্রিয়ভাবে re-render করবে না।

## Part 8 — Common mistakes

| ভুল                                                 | সঠিক পদ্ধতি                                          |
| --------------------------------------------------- | ---------------------------------------------------- |
| `let age: number = "25"`                            | `let age: number = 25`                               |
| `const score = 10; score = 20`                      | `let score = 10` ব্যবহার করো, যদি reassign করতে হয়   |
| সব variable-এ অপ্রয়োজনীয় annotation লেখা            | সহজ ক্ষেত্রে inference ব্যবহার করো                   |
| `const` object-এর property কখনো বদলানো যাবে না ভাবা | Property mutation ও variable reassignment আলাদা বিষয় |
| TypeScript error এড়িয়ে যাওয়া                        | Error message বুঝে type ঠিক করো                      |

## Part 9 — Practice tasks

নিজে `src/main.ts`-এ code লিখে প্রতিটি task সম্পন্ন করো।

## Practice checklist

0/6 complete

Task 1 — Variables

name, age ও isStudent variable তৈরি করো সঠিক type দিয়ে।

Task 2 — Reassignment

let দিয়ে score তৈরি করে value পরিবর্তন করো।

Task 3 — Const

const দিয়ে country তৈরি করো এবং reassign করলে কী error হয় দেখো।

Task 4 — Inference

Type annotation ছাড়া string, number ও boolean variable তৈরি করো।

Task 5 — Function

দুটি number parameter নেওয়া multiply() function তৈরি করো।

Task 6 — Debugging

number variable-এ string assign করে npm run typecheck চালাও।

## Part 10 — Quick quiz

1\. কোন keyword দিয়ে declare করা variable-এ নতুন value assign করা যায়?

const

let

দুটোই সমান

2\. let age = 25; হলে TypeScript সাধারণত কী infer করবে?

string

boolean

number

3\. const country = 'Bangladesh'; হলে কোনটি সত্য?

country-তে অন্য string reassign করা যায়

country-তে reassign করা যায় না

country-এর type number

4\. Type annotation কোনটি?

let age: number = 25

let age = 25

console.log(age)

5\. const user = { age: 25 }; — কোনটি valid?

user = { age: 30 }

user.age = 30

দুটোই invalid

Check Quiz Answers

## Lesson recap

আজকের সবচেয়ে গুরুত্বপূর্ণ নিয়মগুলো:

1. Default হিসেবে `const` ব্যবহার করো; reassign করতে হলে `let`।
2. `: string`, `: number`, `: boolean` হলো type annotation।
3. Initial value দেখে TypeScript নিজেই type নির্ধারণ করতে পারে—এটাই type inference।
4. ভুল type assign করলে TypeScript error দেখায়।
5. React/Next.js-এ props, state ও API data-তে এই ধারণাগুলো নিয়মিত কাজে লাগবে।

পরবর্তী lesson: M01.04 — TypeScript Basic Types Deep Dive। সেখানে `string`, `number`, `boolean`, `null`, `undefined`, `any`, `unknown`, `void` এবং `never` বিস্তারিতভাবে শিখব, runnable examples ও practice tasks-সহ।

---
# M01.04 — TypeScript Basic Types Deep Dive

আজ আমরা TypeScript-এর ১০টি গুরুত্বপূর্ণ type শিখব। এগুলো ভালোভাবে বুঝলে React ও Next.js-এর props, state, API response এবং function-এর type নির্ধারণ করা অনেক সহজ হবে।

## Lesson objectives

Basic → Practical → Advanced concepts

string

number

boolean

null

undefined

any

unknown

void

never

Type narrowing

## 1. `string` — Text data

যখন কোনো variable-এ text বা লেখা রাখবে, তখন `string` type ব্যবহার করবে।

```
let userName: string = "Atiar";
let country: string = "Bangladesh";
let message: string = "Hello TypeScript";

console.log(userName);
console.log(country);
console.log(message);
```

Output:

```
Atiar
Bangladesh
Hello TypeScript
```

### String-এর সঙ্গে কাজ

```
const firstName: string = "Atiar";
const lastName: string = "Rahman";

const fullName: string = `${firstName} ${lastName}`;

console.log(fullName);
console.log(fullName.length);
console.log(fullName.toUpperCase());
```

এখানে:

- `${...}` দিয়ে template literal-এ variable ব্যবহার করা যায়।
- `.length` text-এর দৈর্ঘ্য দেয়।
- `.toUpperCase()` বড় হাতের অক্ষরে রূপান্তর করে।

### ভুল উদাহরণ

```
let userName: string = "Atiar";

// Error
userName = 123;
```

কারণ `123` একটি number, string নয়।

React example:

```
type UserProps = {
  name: string;
};

function UserCard({ name }: UserProps) {
  return <h2>Welcome, {name}</h2>;
}
```

এখানে `name` অবশ্যই string হতে হবে।

## 2. `number` — Numeric data

TypeScript-এ integer ও decimal-এর জন্য আলাদা `int` বা `float` type নেই। উভয় ক্ষেত্রেই `number` ব্যবহার করা হয়।

```
const age: number = 25;
const price: number = 1499.99;
const temperature: number = -5;

console.log(age);
console.log(price);
console.log(temperature);
```

### Arithmetic operations

```
const a: number = 20;
const b: number = 5;

console.log(a + b); // 25
console.log(a - b); // 15
console.log(a * b); // 100
console.log(a / b); // 4
console.log(a % b); // 0
```

### Practical example: Product price

```
const price: number = 1500;
const quantity: number = 3;

const total: number = price * quantity;

console.log("Total price:", total);
```

Output:

```
Total price: 4500
```

মনে রাখবে, JavaScript-এ `typeof NaN`-ও `"number"` দেয়। তাই কোনো numeric calculation-এর ফল valid কি না, সেটি আলাদাভাবে পরীক্ষা করতে হতে পারে।

## 3. `boolean` — True অথবা false

Boolean-এর মাত্র দুটি value আছে:

- `true`
- `false`

```
const isLoggedIn: boolean = true;
const isAdmin: boolean = false;

console.log(isLoggedIn);
console.log(isAdmin);
```

### Conditional logic

```
const isLoggedIn: boolean = true;

if (isLoggedIn) {
  console.log("Welcome to dashboard");
} else {
  console.log("Please login");
}
```

Output:

```
Welcome to dashboard
```

### React example

```
type ButtonProps = {
  isDisabled: boolean;
};

function SubmitButton({ isDisabled }: ButtonProps) {
  return (
    <button disabled={isDisabled}>
      Submit
    </button>
  );
}
```

`isDisabled` সত্য হলে button disabled হবে।

## 4. `null` — ইচ্ছাকৃতভাবে কোনো value নেই

`null` সাধারণত বোঝায়, কোনো value ইচ্ছাকৃতভাবে অনুপস্থিত।

```
let selectedUser: string | null = null;

selectedUser = "Atiar";

console.log(selectedUser);
```

এখানে `string | null` হলো union type। অর্থাৎ variable-টি string অথবা null—দুই ধরনের value নিতে পারবে।

### Practical example

ধরো, একটি dashboard-এ কোনো user select করা হয়নি।

```
let selectedProduct: string | null = null;

function selectProduct(product: string): void {
  selectedProduct = product;
}

selectProduct("Laptop");

console.log(selectedProduct);
```

প্রথমে value `null`, পরে `"Laptop"`।

গুরুত্বপূর্ণ: `strictNullChecks` চালু থাকলে শুধু `string` type-এ `null` assign করা যায় না। তাই `string | null` স্পষ্টভাবে লেখা ভালো।

## 5. `undefined` — Value এখনো নির্ধারিত নয়

`undefined` সাধারণত বোঝায়, কোনো variable বা property-তে value নির্ধারণ করা হয়নি, অথবা কোনো function expected value return করেনি।

```
let userName: string | undefined;

console.log(userName);
```

Output:

```
undefined
```

### Optional property

```
type User = {
  name: string;
  nickname?: string;
};

const user: User = {
  name: "Atiar",
};

console.log(user.nickname);
```

Output:

```
undefined
```

`nickname?` মানে property-টি দেওয়া ঐচ্ছিক। Property না থাকলে সেটির value পড়ার সময় `undefined` পাওয়া যায়।

### `null` বনাম `undefined`

| বিষয়                 | `null`                 | `undefined`            |
| -------------------- | ---------------------- | ---------------------- |
| সাধারণ অর্থ          | ইচ্ছাকৃতভাবে value নেই | Value নির্ধারিত নেই    |
| Example              | `let x = null`         | `let x;`               |
| TypeScript-এ ব্যবহার | `string \\| null`      | `string \\| undefined` |

দুটিই আলাদা value। কোনটি ব্যবহার করবে, তা project-এর data model ও API conventions অনুযায়ী নির্ধারণ করবে।

## 6. `any` — Type checking দুর্বল করে

`any` ব্যবহার করলে TypeScript variable-এর type checking অনেকাংশে বন্ধ করে দেয়।

```
let value: any = 10;

value = "Hello";
value = true;
value = { name: "Atiar" };

console.log(value);
```

সব assignment গ্রহণ করা হবে।

### `any` কেন বিপজ্জনক?

```
let value: any = "Hello";

value.toFixed(2);
```

TypeScript এখানে বাধা দেবে না, কিন্তু runtime-এ `toFixed()` string-এর method নয় বলে error হবে।

### কখন `any` ব্যবহার করবে?

বিশেষ legacy code বা সাময়িক migration-এর সময় প্রয়োজন হতে পারে। তবে নতুন project-এ `any` যতটা সম্ভব এড়িয়ে চলবে।

বিশেষ করে API থেকে data এলে শুধু `any` লিখে নিশ্চিন্ত হওয়া ঠিক নয়। Data সত্যিই প্রত্যাশিত structure-এর কি না, সেটি validate করা প্রয়োজন।

## 7. `unknown` — নিরাপদভাবে অজানা data

`unknown` মানে value-এর type এখনো জানা নেই। `any`-এর মতো যেকোনো value assign করা যায়, কিন্তু ব্যবহার করার আগে type যাচাই করতে হয়।

```
let value: unknown;

value = 100;
value = "Hello";
value = true;
```

এগুলো সব valid।

কিন্তু:

```
let value: unknown = "Hello";

// Error: value-এর type যাচাই করা হয়নি
// console.log(value.toUpperCase());
```

আগে type check করতে হবে:

```
let value: unknown = "Hello";

if (typeof value === "string") {
  console.log(value.toUpperCase());
}
```

Output:

```
HELLO
```

এখানে `typeof value === "string"` condition-এর ভেতরে TypeScript বুঝতে পারে যে `value` string।

### `any` বনাম `unknown`

### `any`

```
let a: any = "hello";
a.toFixed(); // TypeScript বাধা দেয় না
```

ভুল method call-ও type checker এড়িয়ে যেতে পারে।

### `unknown`

```
let b: unknown = "hello";

if (typeof b === "string") {
  console.log(b.toUpperCase());
}
```

ব্যবহারের আগে type check করতে হয়।

Rule: API response, JSON parsing বা external input-এর type আগে থেকে নিশ্চিত না হলে `unknown` দিয়ে শুরু করা প্রায়ই ভালো পদ্ধতি। তবে `unknown` নিজে data validate করে না—runtime validation দরকার হতে পারে।

## 8. `void` — Function-এর নির্দিষ্ট return value নেই

যে function-এর কাজ কিছু করা, কিন্তু কোনো meaningful value return করা নয়, সেখানে `void` ব্যবহার করা যায়।

```
function greet(name: string): void {
  console.log(`Hello, ${name}`);
}

greet("Atiar");
```

Output:

```
Hello, Atiar
```

এখানে `void` হলো function-এর return type।

আরেকটি উদাহরণ:

```
function showNotification(): void {
  console.log("Saved successfully");
}
```

### `void` মানে কি function কিছুই return করতে পারে না?

TypeScript-এ `void`-এর অর্থ হলো caller-এর কাছে কোনো return value ব্যবহারের জন্য নির্দিষ্ট করা হয়নি। বিশেষ করে contextually typed callback-এ `void` function-এর ভেতরে value return করলেও caller সেটি ব্যবহার করার type guarantee পায় না।

Beginner পর্যায়ে মনে রাখো: কোনো function-এর meaningful return value না থাকলে `void` ব্যবহার করো।

## 9. `never` — কখনোই স্বাভাবিকভাবে সম্পন্ন হয় না

`never` ব্যবহার করা হয় এমন value-এর জন্য, যা কখনো তৈরি হয় না, অথবা এমন function-এর return type হিসেবে যা স্বাভাবিকভাবে শেষ হয় না।

### Example A: সবসময় error throw করা

```
function throwError(message: string): never {
  throw new Error(message);
}
```

এই function error throw করে; স্বাভাবিকভাবে কোনো value return করে না।

### Example B: অনন্ত loop

```
function runForever(): never {
  while (true) {
    // কাজ চলতেই থাকবে
  }
}
```

এই function স্বাভাবিকভাবে শেষ হয় না।

### Example C: Exhaustive checking

```
type Status = "success" | "error";

function handleStatus(status: Status): string {
  switch (status) {
    case "success":
      return "Completed";

    case "error":
      return "Failed";

    default: {
      const impossible: never = status;
      return impossible;
    }
  }
}
```

যদি পরে `Status`-এ `"pending"` যোগ করো কিন্তু `switch`-এ সেটি handle না করো, তাহলে `never` assignment-এ TypeScript error দেখাতে পারে। ফলে নতুন case বাদ পড়লে তা শনাক্ত করা যায়।

## 10. `void` বনাম `never`

| বিষয়                        | `void`                                     | `never`                          |
| --------------------------- | ------------------------------------------ | -------------------------------- |
| অর্থ                        | কোনো meaningful return value প্রত্যাশিত নয় | স্বাভাবিকভাবে value পাওয়া অসম্ভব |
| উদাহরণ                      | `console.log()` করে শেষ হওয়া function      | সবসময় error throw করা function   |
| স্বাভাবিকভাবে শেষ হতে পারে? | হ্যাঁ                                      | না                               |

উদাহরণ:

```
function logMessage(): void {
  console.log("Hello");
}

function fail(): never {
  throw new Error("Failed");
}
```

`logMessage()` শেষ হয়, কিন্তু `fail()` error throw করে স্বাভাবিক execution বন্ধ করে দেয়।

## 11. Type narrowing: একসঙ্গে কয়েকটি type ব্যবহার

React ও Next.js-এ এটি খুব কাজে লাগবে।

```
function printValue(value: string | number): void {
  if (typeof value === "string") {
    console.log(value.toUpperCase());
  } else {
    console.log(value.toFixed(2));
  }
}

printValue("hello");
printValue(12.5);
```

Output:

```
HELLO
12.50
```

এখানে `string | number` অর্থ দুই ধরনের value-ই গ্রহণযোগ্য। `typeof` দিয়ে type পরীক্ষা করার পর প্রতিটি branch-এ সঠিক operation ব্যবহার করা হয়েছে।

### Next.js-এ বাস্তব উদাহরণ

ধরো, কোনো API থেকে user-এর নাম আসতে পারে, আবার `null`-ও আসতে পারে।

```
type ProfileProps = {
  name: string | null;
};

function Profile({ name }: ProfileProps) {
  if (name === null) {
    return <p>No user selected</p>;
  }

  return <h2>Welcome, {name.toUpperCase()}</h2>;
}
```

`name` null হলে component প্রথম branch-এ চলে যায়। অন্য branch-এ TypeScript জানে `name` string।

## 12. Runnable practical project

আগের `typescript-course` project-এর `src/main.ts` ফাইলটি নিচের code দিয়ে পরীক্ষা করো।

```

const userName: string = "Atiar";
const age: number = 25;
const isLoggedIn: boolean = true;

let selectedUser: string | null = null;

const nickname: string | undefined = undefined;

let externalData: unknown = "TypeScript";

function greet(name: string): void {
  console.log(`Hello, ${name}`);
}

function fail(message: string): never {
  throw new Error(message);
}

function displayData(value: unknown): void {
  if (typeof value === "string") {
    console.log(value.toUpperCase());
  } else if (typeof value === "number") {
    console.log(value.toFixed(2));
  } else {
    console.log("Unsupported data type");
  }
}

console.log(userName, age, isLoggedIn);
console.log(selectedUser, nickname);

greet(userName);
displayData(externalData);
displayData(99);

```

এটি চালাতে:

```
npm run typecheck
npm run dev
```

Expected output:

```
Atiar 25 true
null undefined
Hello, Atiar
TYPESCRIPT
99.00
```

এই উদাহরণে `fail()` function সংজ্ঞায়িত করা হয়েছে, কিন্তু call করা হয়নি—কারণ call করলে error throw হবে এবং program-এর স্বাভাবিক execution থেমে যাবে।

## 13. Practice tasks

## Practice checklist

0/8

Task 1 — String

name নামে string variable তৈরি করো এবং uppercase output দেখাও।

Task 2 — Number

price ও quantity দিয়ে total price বের করো।

Task 3 — Boolean

isLoggedIn true হলে Welcome, false হলে Please login দেখাও।

Task 4 — Null ও undefined

string | null এবং string | undefined-এর দুটি variable তৈরি করো।

Task 5 — Any বনাম unknown

দুটিতে string assign করো; unknown value-কে typeof দিয়ে check করো।

Task 6 — Void

একটি function লেখো যা message print করবে, কিন্তু কোনো value return করবে না।

Task 7 — Never

একটি function লেখো যা Error throw করে।

Task 8 — Type narrowing

string | number গ্রহণ করে string হলে uppercase এবং number হলে fixed(2) output দেবে।

## 14. Quick quiz

1\. কোন type-এ string ও number দুটোই assign করা যায়, কিন্তু ব্যবহারের আগে type check করতে হয়?

any

unknown

void

2\. কোন type স্বাভাবিকভাবে return করে না এমন function-এর জন্য উপযুক্ত?

void

string

never

3\. null গ্রহণ করতে কোন type উপযুক্ত?

string | null

string

number

4\. কোন type true বা false গ্রহণ করে?

number

boolean

void

5\. TypeScript-এ integer ও decimal-এর জন্য সাধারণত কোন type ব্যবহার হয়?

int এবং float

decimal

number

Check Answers

## Lesson recap

- `string` → text
- `number` → integer ও decimal
- `boolean` → `true` অথবা `false`
- `null` → ইচ্ছাকৃতভাবে অনুপস্থিত value
- `undefined` → অনির্ধারিত value
- `any` → type checking অনেকাংশে এড়িয়ে যায়
- `unknown` → ব্যবহার করার আগে type check করতে হয়
- `void` → function-এর meaningful return value নেই
- `never` → স্বাভাবিকভাবে value পাওয়া যায় না

পরবর্তী lesson: M01.05 — TypeScript Arrays, Tuples ও Object Basics। সেখানে typed arrays, tuple-এর fixed structure, object properties, optional properties এবং React component-এর data structure নিয়ে বিস্তারিত শিখব।

----
# M01.05 — TypeScript Arrays, Tuples ও Object Basics

এই lesson-এ আমরা শিখব কীভাবে TypeScript-এ একাধিক data সংরক্ষণ করতে হয়, নির্দিষ্ট structure-এর data তৈরি করতে হয় এবং React/Next.js component-এ type-safe data ব্যবহার করতে হয়।

## আজকের Learning Goals

Typed Arrays — একই ধরনের বা একাধিক ধরনের data রাখা

Tuples — নির্দিষ্ট position-এ নির্দিষ্ট type রাখা

Objects — property ও value-এর type নির্ধারণ

Optional ও readonly properties

Nested objects ও object arrays

React component-এর জন্য type-safe data structure

0 / 6 topics completed

## 1. TypeScript Array কী?

Array হলো এমন একটি data structure যেখানে একাধিক value একটি variable-এর মধ্যে রাখা যায়।

JavaScript-এ:

```
const numbers = [10, 20, 30, 40];
const names = ["Rahim", "Karim", "Atiar"];
```

TypeScript-এ আমরা চাইলে array-তে কী ধরনের value রাখা যাবে, তা নির্দিষ্ট করে দিতে পারি।

### 1.1 Number Array

`src/main.ts` ফাইলে লিখো:

```
const numbers: number[] = [10, 20, 30, 40];

console.log(numbers);
console.log(numbers[0]);
console.log(numbers[2]);
```

Output:

```
[10, 20, 30, 40]
10
30
```

ব্যাখ্যা:

- `numbers` হলো variable।
- `number[]` মানে number-এর array।
- `numbers[0]` হলো প্রথম element।
- Array-এর index শুরু হয় `0` থেকে।

এবার ভুল data যোগ করার চেষ্টা করো:

```
const numbers: number[] = [10, 20, 30];

numbers.push(40);      // ঠিক আছে
numbers.push("hello"); // TypeScript error
```

কারণ `numbers` array-তে শুধু number রাখা যাবে।

### 1.2 String Array

```
const students: string[] = [
    "Rahim",
    "Karim",
    "Atiar"
];

students.push("Sakib");

console.log(students);
```

Output:

```
["Rahim", "Karim", "Atiar", "Sakib"]
```

কিন্তু নিচের code-টি ভুল:

```
students.push(100);
```

কারণ `students` হলো `string[]`।

### 1.3 Boolean Array

```
const attendance: boolean[] = [
    true,
    false,
    true
];

console.log(attendance);
```

এখানে প্রতিটি value অবশ্যই `true` অথবা `false` হতে হবে।

### 1.4 Alternative Syntax: `Array<T>`

Array type লেখার দুটি প্রচলিত পদ্ধতি আছে।

```
const numbers1: number[] = [10, 20, 30];

const numbers2: Array<number> = [10, 20, 30];

const names1: string[] = ["Rahim", "Karim"];

const names2: Array<string> = ["Rahim", "Karim"];
```

দুটি syntax-ই সঠিক। সাধারণ application code-এ `number[]` ও `string[]` syntax বেশি দেখা যায়।

## 2. Mixed Type Array — Union Types

কখনো একটি array-তে একাধিক type-এর value রাখতে হতে পারে।

যেমন, একটি array-তে number ও string দুটোই থাকবে।

```
const data: (string | number)[] = [
    "Atiar",
    25,
    "Bangladesh",
    100
];

console.log(data);
```

এখানে:

```
(string | number)[]
```

মানে array-তে `string` অথবা `number` রাখা যাবে।

নিচের code-টিও সঠিক:

```
const values: (string | number)[] = [];

values.push("Hello");
values.push(100);
values.push("TypeScript");

// values.push(true); // Error
```

### Union type-এর parentheses কেন?

```
const a: (string | number)[] = ["Hello", 10];
```

এখানে `string | number` union type-টি পুরো array-এর element type।

মনে রাখবে:

- `string[]` → শুধু string।
- `number[]` → শুধু number।
- `(string | number)[]` → string অথবা number।

### 2.1 Array থেকে data পড়া

```
const scores: number[] = [70, 85, 92];

console.log(scores.length); // 3
console.log(scores[0]);     // 70

scores.push(95);
console.log(scores.length); // 4
```

Array-এর গুরুত্বপূর্ণ methods:

| Method       | কাজ                                      |
| ------------ | ---------------------------------------- |
| `push()`     | শেষে value যোগ করে                       |
| `pop()`      | শেষ value সরিয়ে দেয়                    |
| `map()`      | প্রতিটি element থেকে নতুন array তৈরি করে |
| `filter()`   | শর্ত মেনে element বেছে নেয়              |
| `find()`     | শর্ত মেনে প্রথম element খুঁজে দেয়       |
| `includes()` | নির্দিষ্ট value আছে কি না দেখে           |

উদাহরণ:

```
const prices: number[] = [100, 200, 300, 400];

const doubled = prices.map(price => price * 2);

const expensive = prices.filter(price => price >= 300);

const found = prices.find(price => price === 200);

console.log(doubled);   // [200, 400, 600, 800]
console.log(expensive); // [300, 400]
console.log(found);     // 200
```

TypeScript এখানে callback parameter `price`-এর type নিজে থেকেই বুঝতে পারে। একে type inference বলে।

## 3. Tuple কী?

Array-তে সাধারণত একই ধরনের একাধিক value রাখা হয়। কিন্তু কখনো আমাদের নির্দিষ্ট position-এ নির্দিষ্ট type-এর value দরকার হয়। তখন Tuple কাজে আসে।

ধরো, একটি user record-এ থাকবে:

1. User ID — number
2. User name — string
3. Is active — boolean

Tuple দিয়ে:

```
const user: [number, string, boolean] = [
    101,
    "Atiar",
    true
];

console.log(user[0]); // 101
console.log(user[1]); // Atiar
console.log(user[2]); // true
```

Tuple type:

```
[number, string, boolean]
```

এখানে position অনুযায়ী type নির্ধারিত।

### Array বনাম Tuple

Array

```
const a: number[] = [
    10, 20, 30
];
```

একই type-এর অনেক value।

Tuple

```
const t: [
    number, string
] = [10, "Hi"];
```

প্রতিটি position-এর type নির্দিষ্ট।

### 3.1 Tuple-তে ভুল type দিলে

```
const user: [number, string] = [
    101,
    "Atiar"
];

// const wrong: [number, string] = ["Atiar", 101];
// Error: position অনুযায়ী type মেলেনি
```

Tuple-এর প্রথম position-এ number এবং দ্বিতীয় position-এ string দরকার।

### 3.2 Tuple-তে optional element

কখনো তৃতীয় value ঐচ্ছিক হতে পারে।

```
const user1: [number, string, boolean?] = [
    101,
    "Atiar"
];

const user2: [number, string, boolean?] = [
    102,
    "Rahim",
    true
];
```

এখানে `boolean?` মানে তৃতীয় value না দিলেও চলবে।

### 3.3 Readonly Tuple

```
const coordinates: readonly [number, number] = [
    23.81,
    90.41
];

// coordinates[0] = 25; // Error
// coordinates.push(100); // Error
```

`readonly` ব্যবহার করলে tuple-এর element পরিবর্তন করা যায় না এবং এতে `push()`-এর মতো mutation method-ও ব্যবহার করা যায় না।

### Tuple কখন ব্যবহার করবে?

Tuple ব্যবহার করতে পারো:

- নির্দিষ্ট format-এর coordinates-এ।
- নির্দিষ্ট structure-এর pair বা ছোট record-এ।
- কিছু function থেকে একাধিক value একসঙ্গে return করার ক্ষেত্রে।

তবে সাধারণ user, product বা API response-এর data structure তৈরির সময় Object অনেক বেশি readable।

## 4. TypeScript Object Basics

Object হলো key-value pair-এর collection।

JavaScript object:

```
const user = {
    name: "Atiar",
    age: 25,
    isActive: true
};
```

TypeScript-এ:

```
const user: {
    name: string;
    age: number;
    isActive: boolean;
} = {
    name: "Atiar",
    age: 25,
    isActive: true
};

console.log(user.name);
console.log(user.age);
```

এখানে object-এর প্রত্যেকটি property-এর type নির্ধারণ করা হয়েছে।

- `name: string` → name হবে string।
- `age: number` → age হবে number।
- `isActive: boolean` → isActive হবে boolean।

### 4.1 ভুল property type

```
const student: {
    name: string;
    age: number;
} = {
    name: "Rahim",
    age: 22
};

// student.age = "twenty-two"; // Error
student.age = 23; // ঠিক আছে
```

TypeScript ভুল type-এর value assignment করতে বাধা দেয়।

### 4.2 Property বাদ দিলে

```
const student: {
    name: string;
    age: number;
} = {
    name: "Rahim"
};
```

এখানে TypeScript error হবে, কারণ `age` একটি required property।

```
const student: {
    name: string;
    age: number;
} = {
    name: "Rahim",
    age: 22
};
```

এবার code সঠিক।

### 4.3 অতিরিক্ত property দিলে

```
const student: {
    name: string;
    age: number;
} = {
    name: "Rahim",
    age: 22,
    email: "rahim@example.com"
};
```

এই object literal-এ অতিরিক্ত `email` property দেওয়ায় TypeScript error দেখাবে। যদি email দরকার হয়, object type-এ সেটিও declare করতে হবে।

```
const student: {
    name: string;
    age: number;
    email: string;
} = {
    name: "Rahim",
    age: 22,
    email: "rahim@example.com"
};
```

## 5. Optional Properties — `?`

সব property সব সময় থাকা বাধ্যতামূলক নয়। যেমন, একজন user-এর `phone` থাকতে পারে, আবার নাও থাকতে পারে।

এক্ষেত্রে `?` ব্যবহার করা হয়।

```
type User = {
    name: string;
    age: number;
    phone?: string;
};

const user1: User = {
    name: "Atiar",
    age: 25
};

const user2: User = {
    name: "Rahim",
    age: 22,
    phone: "01700000000"
};
```

এখানে `phone?` মানে phone property ঐচ্ছিক।

গুরুত্বপূর্ণ: Optional property-এর value পড়লে সেটি `undefined` হতে পারে।

```
console.log(user1.phone); // undefined
console.log(user2.phone); // "01700000000"
```

নিরাপদভাবে ব্যবহার:

```
if (user1.phone !== undefined) {
    console.log(user1.phone.toUpperCase());
}
```

অথবা:

```
console.log(user1.phone?.toUpperCase());
```

দ্বিতীয় উদাহরণে optional chaining (`?.`) ব্যবহার করা হয়েছে। `phone` না থাকলে expression-টি `undefined` return করবে, error দেবে না।

## 6. `type` Alias — একই Object Type বারবার ব্যবহার

প্রতিবার পুরো object type লেখা কষ্টকর। তাই `type` alias ব্যবহার করতে পারি।

```
type Student = {
    id: number;
    name: string;
    age: number;
    email?: string;
};

const student1: Student = {
    id: 1,
    name: "Atiar",
    age: 25
};

const student2: Student = {
    id: 2,
    name: "Rahim",
    age: 22,
    email: "rahim@example.com"
};
```

এখন `Student` হলো একটি reusable type।

### একাধিক function-এ একই type ব্যবহার

```
type Student = {
    id: number;
    name: string;
    marks: number;
};

function showStudent(student: Student): void {
    console.log(student.name);
    console.log(student.marks);
}

function isPassed(student: Student): boolean {
    return student.marks >= 40;
}

const student: Student = {
    id: 1,
    name: "Atiar",
    marks: 85
};

showStudent(student);
console.log(isPassed(student)); // true
```

`Student` type একবার define করে একাধিক জায়গায় ব্যবহার করা হয়েছে।

## 7. `readonly` Properties

কিছু property তৈরি করার পরে পরিবর্তন করা উচিত নয়। যেমন, একটি user-এর ID।

```
type User = {
    readonly id: number;
    name: string;
};

const user: User = {
    id: 101,
    name: "Atiar"
};

user.name = "Rahim"; // ঠিক আছে

// user.id = 202; // Error
```

`readonly` TypeScript-এর type checking-এর সময় পরিবর্তন আটকায়। এটি নিজে থেকে runtime-এ object-কে immutable করে না।

মনে রাখবে:

- `?` → property না থাকলেও চলবে।
- `readonly` → property-টি TypeScript-এর মাধ্যমে reassignment করা যাবে না।

## 8. Nested Objects — Object-এর ভেতরে Object

বাস্তব application-এ user-এর address, company বা profile-এর মতো nested data থাকে।

```
type Address = {
    city: string;
    country: string;
};

type User = {
    id: number;
    name: string;
    address: Address;
};

const user: User = {
    id: 101,
    name: "Atiar",
    address: {
        city: "Dhaka",
        country: "Bangladesh"
    }
};

console.log(user.name);
console.log(user.address.city);
console.log(user.address.country);
```

এখানে `Address` type-টি `User` type-এর মধ্যে reuse করা হয়েছে।

Structure:

User

id · name · address

Address

city · country

Nested object-এ ভুল type-ও ধরা পড়ে:

```
const user: User = {
    id: 101,
    name: "Atiar",
    address: {
        city: "Dhaka",
        country: "Bangladesh"
    }
};

// user.address.city = 123; // Error
```

## 9. Object Array — Real Project Example

ধরো, একটি educational website-এ অনেক student-এর data রাখতে হবে।

```
type Student = {
    id: number;
    name: string;
    marks: number;
    isActive: boolean;
};

const students: Student[] = [
    {
        id: 1,
        name: "Atiar",
        marks: 85,
        isActive: true
    },
    {
        id: 2,
        name: "Rahim",
        marks: 72,
        isActive: true
    },
    {
        id: 3,
        name: "Karim",
        marks: 35,
        isActive: false
    }
];

console.log(students);
```

`Student[]` অর্থ হলো Student object-এর array।

### 9.1 Array-এর data loop করা

```
students.forEach((student) => {
    console.log(student.name, student.marks);
});
```

এখানে `student`-এর type TypeScript নিজে থেকে `Student` হিসেবে infer করে।

### 9.2 শুধু পাশ করা student বের করা

```
const passedStudents = students.filter(
    (student) => student.marks >= 40
);

console.log(passedStudents);
```

### 9.3 শুধু নামের array তৈরি করা

```
const studentNames = students.map(
    (student) => student.name
);

console.log(studentNames);
```

### 9.4 ID দিয়ে একজন student খোঁজা

```
const student = students.find(
    (student) => student.id === 2
);

console.log(student?.name);
```

`find()` কোনো student না পেলে `undefined` return করতে পারে। তাই এখানে `?.` ব্যবহার করা হয়েছে।

## 10. React Component-এ TypeScript Object ব্যবহার

এবার সবচেয়ে গুরুত্বপূর্ণ অংশ: React ও Next.js-এ এই জ্ঞান কীভাবে কাজে লাগবে।

ধরো, তুমি একটি `UserCard` component বানাবে। Parent component থেকে user-এর data props হিসেবে আসবে।

### Project structure

```
src/
├── types/
│   └── user.ts
├── components/
│   └── UserCard.tsx
└── App.tsx
```

এই উদাহরণটি React + TypeScript project-এর জন্য। আগের সাধারণ TypeScript project-এ `.tsx` ফাইল চালাতে React setup প্রয়োজন হবে।

### Step 1: User type তৈরি করো

`src/types/user.ts`

```
export type User = {
    id: number;
    name: string;
    email: string;
    avatar?: string;
    isActive: boolean;
};
```

এখানে:

- `id` হলো number।
- `name` ও `email` হলো string।
- `avatar?` ঐচ্ছিক।
- `isActive` হলো boolean।

### Step 2: Component তৈরি করো

`src/components/UserCard.tsx`

```
import type { User } from "../types/user";

type UserCardProps = {
    user: User;
};

export default function UserCard({
    user
}: UserCardProps) {
    return (
        <article>
            <h2>{user.name}</h2>
            <p>{user.email}</p>

            <p>
                Status: {user.isActive ? "Active" : "Inactive"}
            </p>

            {user.avatar && (
                <img
                    src={user.avatar}
                    alt={user.name}
                    width={100}
                />
            )}
        </article>
    );
}
```

এখানে `UserCardProps`-এর মধ্যে `user: User` আছে। অর্থাৎ component-টি একটি `User` object আশা করে।

`avatar` না থাকলে image render হবে না।

### Step 3: Parent component থেকে data পাঠাও

`src/App.tsx`

```
import UserCard from "./components/UserCard";
import type { User } from "./types/user";

const currentUser: User = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com",
    isActive: true
};

export default function App() {
    return (
        <main>
            <h1>User Profile</h1>
            <UserCard user={currentUser} />
        </main>
    );
}
```

এখানে parent component-এর `currentUser` object child component-এর `user` prop হিসেবে পাঠানো হয়েছে।

### Step 4: একাধিক UserCard render করা

```
import UserCard from "./components/UserCard";
import type { User } from "./types/user";

const users: User[] = [
    {
        id: 1,
        name: "Atiar",
        email: "atiar@example.com",
        isActive: true
    },
    {
        id: 2,
        name: "Rahim",
        email: "rahim@example.com",
        isActive: false
    }
];

export default function App() {
    return (
        <main>
            {users.map((user) => (
                <UserCard key={user.id} user={user} />
            ))}
        </main>
    );
}
```

এখানে `User[]` ব্যবহার করে একাধিক user রাখা হয়েছে। `.map()` প্রতিটি user-এর জন্য একটি component তৈরি করছে, আর `key={user.id}` React-কে প্রতিটি item আলাদাভাবে শনাক্ত করতে সাহায্য করে।

এটাই বাস্তবে React/Next.js-এ TypeScript object ও array ব্যবহারের একটি সাধারণ pattern।

## 11. Common Mistakes

| ভুল                                           | সঠিক পদ্ধতি                              |
| --------------------------------------------- | ---------------------------------------- |
| `const ids: number = [1, 2]`                  | `const ids: number[] = [1, 2]`           |
| `phone: string` লিখে phone বাদ দেওয়া         | প্রয়োজন হলে `phone?: string`            |
| Tuple-তে type-এর position অদলবদল করা          | নির্দিষ্ট position অনুযায়ী value দেওয়া |
| প্রতিটি component-এ object type আবার লেখা     | reusable `type` alias ব্যবহার করা        |
| `find()`-এর result সবসময় পাওয়া যাবে ভাবা    | `undefined` হতে পারে, তাই check করা      |
| API data-কে শুধু type দিলেই validate হয় ভাবা | runtime validation আলাদা বিষয়           |

গুরুত্বপূর্ণ: TypeScript type compile-time-এ সাহায্য করে। Backend বা API থেকে আসা data সত্যিই নির্ধারিত type-এর কি না, TypeScript একা runtime-এ যাচাই করে না।

## 12. Practice Tasks

এগুলো নিজে `src/main.ts`-এ করে দেখো। প্রথমে সমাধান না দেখে চেষ্টা করো।

Task 1 — Number Array

৫টি number-এর একটি typed array তৈরি করো। সব number-এর যোগফল বের করো।

Task 2 — Tuple

একটি tuple তৈরি করো: id number, name string, active boolean।

Task 3 — Product Object

Product type বানাও: id, name, price এবং optional description।

Task 4 — Product Array

কমপক্ষে ৩টি product রাখো। price 1000-এর বেশি এমন product filter করো।

Task 5 — Nested Object

একটি Employee type বানাও, যার মধ্যে name এবং address (city, country) থাকবে।

Task 6 — React Props

একটি ProductCard component তৈরি করো, যা Product object prop হিসেবে নেবে।

0 / 6 tasks completed

## 13. Quick Quiz

1\. \`string[]\` বলতে কী বোঝায়?

শুধু একটি string

string-এর array

string ও number-এর tuple

2\. কোন declaration-এ দ্বিতীয় element অবশ্যই string?

number[]

(number | string)[]

[number, string]

3\. \`email?: string\`-এর অর্থ কী?

email number হতে পারে

email optional

email অবশ্যই empty string

4\. \`readonly id: number\` কী করে?

id-কে string বানায়

id optional করে

TypeScript-এ id reassignment আটকায়

5\. \`Student[]\` কী বোঝায়?

Student object-এর array

একটি Student object

শুধু Student-এর নাম

## আজকের Lesson Summary

- `number[]`, `string[]` দিয়ে typed array তৈরি করতে পারো।
- `(string | number)[]` দিয়ে union type-এর array তৈরি করা যায়।
- Tuple-তে position অনুযায়ী type নির্দিষ্ট করা হয়।
- Object-এর property-তে type নির্ধারণ করা যায়।
- `?` optional property এবং `readonly` reassignment restriction বোঝায়।
- `type` alias দিয়ে reusable data structure তৈরি করা যায়।
- React component-এ object type props হিসেবে পাঠানো যায় এবং object array থেকে component render করা যায়।

পরবর্তী lesson: M01.06 — TypeScript Type Inference, Type Annotation ও `as const`। সেখানে TypeScript কীভাবে নিজে type বুঝে, কখন explicit type লিখবে, literal types কী এবং `as const` কখন ব্যবহার করবে, সেগুলো শিখব।

----
# M01.06 — TypeScript Type Inference, Type Annotation ও `as const`

এই lesson-এ আমরা শিখব TypeScript কীভাবে নিজে থেকে variable-এর type বুঝে, কখন নিজের হাতে type লিখতে হয়, কেন literal type গুরুত্বপূর্ণ এবং `as const` কীভাবে ব্যবহার করতে হয়।

React ও Next.js-এ কাজ করার সময় এই বিষয়গুলো খুবই গুরুত্বপূর্ণ। কারণ সঠিক type inference বুঝলে অপ্রয়োজনীয় type annotation কম লিখেও নিরাপদ code তৈরি করতে পারবে।

## আজকের Learning Roadmap

1\. Type Inference কী?

2\. Type Annotation কী?

3\. Inference বনাম Annotation

4\. Literal Types

5\. `as const` বিস্তারিত

6\. `const` বনাম `as const`

7\. React ও Next.js practical examples

8\. Common mistakes, practice ও quiz

## 1. Type Inference কী?

Type Inference হলো TypeScript-এর এমন একটি ক্ষমতা, যার মাধ্যমে তুমি আলাদা করে type না লিখলেও TypeScript code দেখে type অনুমান করতে পারে।

### Example 1: String inference

`src/main.ts` ফাইলে লেখো:

```
let username = "Atiar";

console.log(username);
```

এখানে তুমি লেখোনি:

```
let username: string = "Atiar";
```

তারপরও TypeScript বুঝতে পারে `username` একটি string variable।

এবার:

```
let username = "Atiar";

username = "Rahim"; // ঠিক আছে

// username = 100; // TypeScript error
```

কারণ TypeScript শুরুতে `username`-এর type `string` হিসেবে infer করেছে।

### Example 2: Number inference

```
let age = 25;

age = 30; // ঠিক আছে

// age = "twenty-five"; // Error
```

এখানে TypeScript `age`-কে `number` হিসেবে infer করেছে।

### Example 3: Boolean inference

```
let isLoggedIn = true;

isLoggedIn = false; // ঠিক আছে

// isLoggedIn = "yes"; // Error
```

### Example 4: Array inference

```
const numbers = [10, 20, 30];

numbers.push(40); // ঠিক আছে

// numbers.push("50"); // Error
```

TypeScript এখানে array-টিকে `number[]` হিসেবে infer করে।

### Example 5: Object inference

```
const user = {
    name: "Atiar",
    age: 25,
    isActive: true
};

console.log(user.name);
console.log(user.age);
```

TypeScript object-এর structure নিজে থেকে বুঝতে পারে:

```
{
    name: string;
    age: number;
    isActive: boolean;
}
```

এই structure infer করার ফলে নিচের code-টি error দেবে:

```
// user.email = "atiar@example.com";
```

কারণ inferred object type-এ `email` property নেই।

মূল কথা: TypeScript সব জায়গায় type লিখতে বাধ্য করে না। অনেক ক্ষেত্রে value থেকেই type অনুমান করে।

## 2. Type Annotation কী?

Type Annotation হলো যখন তুমি নিজে variable, parameter, property বা function return value-এর type লিখে দাও।

Syntax:

```
let variableName: type = value;
```

### Example 1: Explicit annotation

```
let username: string = "Atiar";
let age: number = 25;
let isActive: boolean = true;
```

এখানে তুমি TypeScript-কে স্পষ্টভাবে জানিয়ে দিয়েছ প্রতিটি variable-এর type কী।

### Example 2: Annotation ছাড়া বনাম annotation-সহ

```
// Inference
let city = "Dhaka";

// Annotation
let country: string = "Bangladesh";
```

দুটি code-ই সঠিক।

তাহলে কোনটি ব্যবহার করবে?

যখন TypeScript সহজেই type বুঝতে পারে, তখন সাধারণত inference ব্যবহার করাই ভালো।

```
const price = 500;
const productName = "Keyboard";
const isAvailable = true;
```

অপ্রয়োজনীয়ভাবে একই type আবার লেখার দরকার নেই।

### 2.1 কখন Annotation দরকার?

যখন variable-এর initial value নেই, অথবা তুমি নির্দিষ্ট type structure ঘোষণা করতে চাও।

```
let username: string;

username = "Atiar";

// username = 100; // Error
```

আরেকটি উদাহরণ:

```
type User = {
    id: number;
    name: string;
};

const user: User = {
    id: 1,
    name: "Atiar"
};
```

এখানে `User` type ব্যবহার করে object-এর structure স্পষ্ট করা হয়েছে।

### 2.2 Function Parameter Annotation

Function-এর parameter-এর ক্ষেত্রে annotation বিশেষ গুরুত্বপূর্ণ।

```
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(10, 20)); // 30
```

এখানে:

- `a: number` → প্রথম parameter number।
- `b: number` → দ্বিতীয় parameter number।
- `: number` → function-এর return type number।

ভুল argument দিলে TypeScript error দেখাবে:

```
// add("10", 20); // Error
```

### 2.3 Function Return Type

```
function getUsername(): string {
    return "Atiar";
}

function getAge(): number {
    return 25;
}

function isAdmin(): boolean {
    return false;
}
```

TypeScript অনেক সময় function-এর return type নিজে infer করতে পারে:

```
function multiply(a: number, b: number) {
    return a * b;
}
```

এখানে return type `number` infer হবে।

তবে public API, গুরুত্বপূর্ণ business logic বা জটিল function-এ explicit return type দিলে code পড়া এবং maintain করা সহজ হতে পারে।

## 3. Type Inference বনাম Type Annotation

### পার্থক্য

Type Inference

```
const score = 90;
```

TypeScript value দেখে type অনুমান করে।

Type Annotation

```
const score: number = 90;
```

তুমি স্পষ্টভাবে type ঘোষণা করেছ।

| বিষয়                     | Inference                | Annotation                             |
| ------------------------- | ------------------------ | -------------------------------------- |
| Type কে নির্ধারণ করে?     | TypeScript               | তুমি                                   |
| সব সময় type লিখতে হয়?   | না                       | নির্দিষ্ট ক্ষেত্রে                     |
| ছোট variable-এর জন্য      | সাধারণত যথেষ্ট           | ঐচ্ছিক                                 |
| Function parameter        | প্রায়ই annotation দরকার | সাধারণত ব্যবহার করা হয়                |
| Reusable object structure | সব সময় যথেষ্ট নয়       | `type` বা `interface` ব্যবহার করা যায় |

### গুরুত্বপূর্ণ পার্থক্য: Inference সব সময় একই রকম নয়

দেখো:

```
let status = "pending";
```

`let` দিয়ে declaration করলে TypeScript সাধারণত `status`-কে `string` হিসেবে infer করে, শুধু `"pending"` literal type হিসেবে নয়। কারণ `let` variable পরে অন্য string value নিতে পারে।

কিন্তু:

```
const status = "pending";
```

এখানে `status`-এর type সাধারণত `"pending"` literal type হবে। কারণ `const` variable-কে নতুন value assign করা যাবে না।

এই বিষয়টি বুঝতে হলে literal types জানতে হবে।

## 4. Literal Types কী?

Literal type হলো এমন একটি type যেখানে নির্দিষ্ট value-ই অনুমোদিত, পুরো primitive type নয়।

উদাহরণ:

```
let status: "pending" = "pending";
```

এখানে `status` শুধু `"pending"` value নিতে পারবে।

```
let status: "pending" = "pending";

// status = "success"; // Error
```

যদিও `"pending"` এবং `"success"` দুটোই string, কিন্তু `status`-এর type হলো নির্দিষ্ট literal `"pending"`।

### 4.1 String Literal Types

```
type Direction = "left" | "right" | "up" | "down";

let direction: Direction = "left";

direction = "up"; // ঠিক আছে

// direction = "north"; // Error
```

এখানে `Direction` হলো চারটি অনুমোদিত string-এর union।

### 4.2 Number Literal Types

```
type DiceValue = 1 | 2 | 3 | 4 | 5 | 6;

let dice: DiceValue = 3;

dice = 6; // ঠিক আছে

// dice = 7; // Error
```

### 4.3 Boolean Literal Types

Boolean type-এ দুটি value: `true` এবং `false`।

তবে literal type হিসেবে শুধু একটি নির্দিষ্ট value-ও ব্যবহার করতে পারো:

```
type Success = true;

const result: Success = true;

// const result2: Success = false; // Error
```

এ ধরনের literal type সাধারণ application-এ তুলনামূলক কম লাগে, তবে বিশেষ configuration বা API contract-এ কাজে আসতে পারে।

### 4.4 Practical Example: Order Status

ধরো, একটি e-commerce system-এ order-এর status হবে চারটির একটি:

```
type OrderStatus =
    | "pending"
    | "processing"
    | "shipped"
    | "delivered";

function updateOrderStatus(status: OrderStatus): void {
    console.log(`Order status: ${status}`);
}

updateOrderStatus("pending");
updateOrderStatus("shipped");

// updateOrderStatus("cancelled"); // Error
```

এখানে `cancelled` অনুমোদিত নয়, কারণ `OrderStatus`-এ সেটি নেই।

যদি `cancelled`-ও বৈধ status হয়, type-টি update করবে:

```
type OrderStatus =
    | "pending"
    | "processing"
    | "shipped"
    | "delivered"
    | "cancelled";
```

Literal types ব্যবহার করলে typo ও invalid value-এর মতো ভুল অনেক আগেই ধরা যায়।

## 5. `const` বনাম Literal Type

এই দুটি বিষয় সম্পর্কিত, কিন্তু এক নয়।

```
const role = "admin";
```

TypeScript সাধারণত infer করে:

```
const role: "admin" = "admin";
```

অন্যদিকে:

```
let role = "admin";
```

TypeScript সাধারণত infer করে:

```
let role: string = "admin";
```

কারণ `let` দিয়ে value বদলানো সম্ভব:

```
let role = "admin";

role = "user"; // ঠিক আছে
```

কিন্তু:

```
const role = "admin";

// role = "user"; // Error: const reassignment করা যাবে না
```

এখানে একটি সূক্ষ্ম বিষয় আছে: `const` variable-কে পুনরায় assign করা যায় না, কিন্তু `const` দিয়ে তৈরি object-এর property-গুলো স্বয়ংক্রিয়ভাবে readonly হয় না।

## 6. `as const` কী?

`as const` TypeScript-কে বলে যে এই expression-এর type যতটা সম্ভব নির্দিষ্ট বা literal হিসেবে ধরে রাখতে হবে।

এটি সাধারণত তিনটি কাজ করে:

1. Primitive value-কে literal type হিসেবে ধরে রাখে।
2. Object property-গুলোকে `readonly` করে।
3. Array-কে readonly tuple type-এ পরিণত করে।

### 6.1 String-এর সঙ্গে `as const`

```
let status1 = "pending";
const status2 = "pending";
let status3 = "pending" as const;
```

Type-এর ধারণা:

```
// status1: string
// status2: "pending"
// status3: "pending"
```

তবে `status3` একটি `let` variable হলেও `as const`-এর কারণে তার type `"pending"`-এ সীমাবদ্ধ। তাই অন্য string assign করা যাবে না।

```
let status = "pending" as const;

// status = "shipped"; // Error
```

এখানে `as const` variable-টিকে runtime-এ immutable করে না; এটি TypeScript-এর type system-এ literal type তৈরি করে।

### 6.2 Object-এর সঙ্গে `as const`

ধরো, তোমার application-এর configuration:

```
const config = {
    appName: "TypeScript Course",
    version: 1,
    isProduction: false
} as const;
```

TypeScript এটিকে conceptually এমনভাবে দেখে:

```
{
    readonly appName: "TypeScript Course";
    readonly version: 1;
    readonly isProduction: false;
}
```

এখন:

```
console.log(config.appName);

// config.appName = "New App"; // Error
// config.version = 2; // Error
```

`as const` object-এর property-গুলোকে readonly করে এবং value-গুলোকে literal type হিসেবে ধরে রাখে।

### 6.3 Array-এর সঙ্গে `as const`

```
const colors = ["red", "green", "blue"] as const;
```

সাধারণ array হিসেবে এটি `string[]`-এর মতো বিস্তৃত type না হয়ে readonly tuple type পায়:

```
readonly ["red", "green", "blue"]
```

ফলে:

```
console.log(colors[0]); // "red"

// colors.push("yellow"); // Error
// colors[0] = "yellow"; // Error
```

এই array-তে নির্দিষ্ট তিনটি value ও তাদের position type-এর অংশ হয়ে যায়।

## 7. `const` বনাম `as const` — গুরুত্বপূর্ণ পার্থক্য

এটি খুব ভালোভাবে বুঝে রাখো।

```
const user = {
    name: "Atiar",
    age: 25
};

user.name = "Rahim"; // ঠিক আছে

// user = { name: "Karim", age: 30 }; // Error
```

এখানে `const` শুধু variable-টিকে অন্য object দিয়ে reassign করা থেকে আটকায়। Object-এর property বদলানো যায়।

এবার:

```
const user = {
    name: "Atiar",
    age: 25
} as const;

// user.name = "Rahim"; // Error
// user.age = 30; // Error
```

এখানে `as const` property-গুলোকে TypeScript-এর কাছে readonly করেছে।

| বিষয়                    | `const`                                 | `as const`                                   |
| ------------------------ | --------------------------------------- | -------------------------------------------- |
| Variable reassign        | নিষিদ্ধ                                 | নিজে থেকে নয়; declaration-এর ওপর নির্ভর করে |
| Object property পরিবর্তন | সাধারণত অনুমোদিত                        | TypeScript-এ নিষিদ্ধ                         |
| Array mutation           | সাধারণত অনুমোদিত                        | TypeScript-এ নিষিদ্ধ                         |
| Literal types            | Primitive-এর ক্ষেত্রে প্রায়ই infer হয় | Expression-এর values-কে literal হিসেবে ধরে   |
| Runtime freeze           | না                                      | না                                           |

`as const`-কে `Object.freeze()`-এর সমান মনে করবে না। `as const` compile-time type checking-এর জন্য, আর `Object.freeze()` runtime-এ object freeze করে (তবে সাধারণ ব্যবহারে shallow freeze)।

## 8. Practical Project: Application Routes

ধরো, React application-এ তোমার কয়েকটি route path আছে। এগুলো বারবার string হিসেবে লেখার বদলে একটি নির্দিষ্ট configuration-এ রাখতে চাও।

```
const ROUTES = {
    HOME: "/",
    LOGIN: "/login",
    DASHBOARD: "/dashboard"
} as const;

console.log(ROUTES.HOME);
console.log(ROUTES.DASHBOARD);
```

এখন ভুল করে route-এর path পরিবর্তন করার চেষ্টা করলে TypeScript error দেবে:

```
// ROUTES.LOGIN = "/signin"; // Error
```

### 8.1 Route-এর value থেকে union type তৈরি

```
const ROUTES = {
    HOME: "/",
    LOGIN: "/login",
    DASHBOARD: "/dashboard"
} as const;

type RoutePath = typeof ROUTES[keyof typeof ROUTES];
```

এখন `RoutePath`-এর type হবে:

```
type RoutePath = "/" | "/login" | "/dashboard";
```

এই pattern-টি একটু advanced, তবে বুঝে রাখো:

- `typeof ROUTES` → `ROUTES` object-এর type।
- `keyof typeof ROUTES` → `"HOME" | "LOGIN" | "DASHBOARD"`।
- `typeof ROUTES[keyof typeof ROUTES]` → object-এর সব value-এর union।

এখন function-এ এটি ব্যবহার করতে পারো:

```
function navigateTo(path: RoutePath): void {
    console.log(`Navigating to ${path}`);
}

navigateTo(ROUTES.HOME);
navigateTo(ROUTES.LOGIN);

// navigateTo("/settings"); // Error
```

এভাবে route-এর ভুল value compile-time-এ ধরা যায়। তবে এটি শুধু type checking; নিজে থেকে React Router বা Next.js navigation চালায় না।

## 9. React Component-এ Literal Types ও `as const`

ধরো, একটি button component-এর তিনটি variant আছে: `primary`, `secondary` এবং `danger`।

```
type ButtonProps = {
    label: string;
    variant: "primary" | "secondary" | "danger";
};

function Button({ label, variant }: ButtonProps) {
    return (
        <button className={`btn btn-${variant}`}>
            {label}
        </button>
    );
}

export default function App() {
    return (
        <>
            <Button label="Save" variant="primary" />
            <Button label="Cancel" variant="secondary" />
            <Button label="Delete" variant="danger" />
        </>
    );
}
```

এখানে:

```
variant: "primary" | "secondary" | "danger"
```

শুধু তিনটি value অনুমোদন করে।

তাই:

```
// <Button label="Save" variant="success" />
```

এটি error দেবে, যতক্ষণ না `"success"` type-এ যোগ করছ।

### 9.1 `as const` দিয়ে Button variants

```
const BUTTON_VARIANTS = [
    "primary",
    "secondary",
    "danger"
] as const;

type ButtonVariant =
    (typeof BUTTON_VARIANTS)[number];
```

এখানে `ButtonVariant` হবে:

```
type ButtonVariant =
    "primary" | "secondary" | "danger";
```

এখন `ButtonProps`-এ ব্যবহার করো:

```
type ButtonProps = {
    label: string;
    variant: ButtonVariant;
};
```

এতে variant-এর list এক জায়গায় থাকবে, এবং একই list থেকে TypeScript type তৈরি হবে।

## 10. Next.js-এ কোথায় কাজে লাগবে?

Next.js application-এ `as const` এবং literal types ব্যবহার করতে পারো:

- Route বা navigation configuration।
- Status ও role-এর নির্দিষ্ট value।
- Button variant, theme বা UI configuration।
- Static options-এর list।
- নির্দিষ্ট value-সমৃদ্ধ reusable component props।

যেমন, একটি user role:

```
const USER_ROLES = ["admin", "user", "moderator"] as const;

type UserRole = (typeof USER_ROLES)[number];

type User = {
    id: number;
    name: string;
    role: UserRole;
};

const currentUser: User = {
    id: 1,
    name: "Atiar",
    role: "admin"
};
```

ভুল role দিলে error হবে:

```
// const badUser: User = {
//     id: 2,
//     name: "Rahim",
//     role: "superadmin"
// };
```

মনে রাখবে, TypeScript-এর এই type checking runtime authorization-এর বিকল্প নয়। Admin-only API বা page-এ server-side permission check-ও করতে হবে।

## 11. Common Mistakes

### Mistake 1: সব variable-এ annotation লেখা

```
const name: string = "Atiar";
const age: number = 25;
```

এটি ভুল নয়, কিন্তু সহজ ক্ষেত্রে annotation অপ্রয়োজনীয় হতে পারে:

```
const name = "Atiar";
const age = 25;
```

### Mistake 2: `as const`-কে runtime validation মনে করা

```
const settings = {
    mode: "production"
} as const;
```

এটি TypeScript-এর type checking-এ সাহায্য করে। কিন্তু বাইরের API থেকে আসা data যাচাই করে না এবং runtime-এ object freeze করে না।

### Mistake 3: `as const` দিয়ে সব সমস্যার সমাধান করতে চাওয়া

```
let count = 10 as const;

// count = 20; // Error
```

এখানে যদি count পরিবর্তন করা দরকার হয়, তাহলে `as const` ব্যবহার করা ঠিক হবে না।

### Mistake 4: Literal type আর union type গুলিয়ে ফেলা

```
type Status = "pending" | "done";
```

এখানে `Status`-এর দুটি অনুমোদিত literal value আছে। এটি সাধারণ `string` type-এর সমান নয়।

## 12. Hands-on Practice

নিচের tasks-গুলো নিজে `src/main.ts`-এ করো। React-এর task-টি `.tsx` ফাইলে করবে।

Task 1 — Inference

name, age ও isActive variable তৈরি করো। Type annotation না লিখে তাদের type infer হতে দাও।

Task 2 — Annotation

একটি number type variable তৈরি করো, পরে value assign করো। ভুল type assign করলে কী হয় দেখো।

Task 3 — Literal Type

একটি Status type তৈরি করো: "pending", "success", "failed"। একটি function-এ সেটি ব্যবহার করো।

Task 4 — as const

একটি COLORS array-তে red, green ও blue রাখো। as const ব্যবহার করে type পরীক্ষা করো।

Task 5 — Object Config

APP_CONFIG object বানাও, যেখানে appName ও version থাকবে। as const ব্যবহার করো।

Task 6 — React Props

একটি Alert component বানাও যার type হবে "success" | "warning" | "error"।

0 / 6 completed

## 13. Quick Quiz

1\. TypeScript যখন নিজে থেকে type বুঝে, সেটিকে কী বলে?

Type Annotation

Type Inference

Runtime Freeze

2\. \`type Status = "pending" | "done"\` কী তৈরি করে?

যেকোনো string

শুধু number

দুটি নির্দিষ্ট string-এর union

3\. Object-এ \`as const\` দিলে কী হয়?

Properties readonly literal types পায়

Object JSON হয়ে যায়

Object server-এ পাঠানো হয়

4\. \`const user = { age: 20 }\`-এ কোনটি সত্য?

user.age পরিবর্তন করা যায় না

user-কে নতুন object দিয়ে reassign করা যায়

user.age পরিবর্তন করা যায়

5\. \`as const\` কি runtime-এ object freeze করে?

হ্যাঁ

না

শুধু Next.js-এ

## 14. আজকের মূল বিষয়গুলো মনে রাখো

- Type Inference: TypeScript নিজে type অনুমান করে।
- Type Annotation: তুমি স্পষ্টভাবে type ঘোষণা করো।
- Literal Type: নির্দিষ্ট value-ই অনুমোদিত।
- Union Literal Type: একাধিক নির্দিষ্ট value অনুমোদিত।
- `const`: variable-কে পুনরায় assign করা যায় না।
- `as const`: literal types সংরক্ষণ করে এবং object properties/array elements-কে readonly type দেয়।
- React/Next.js: component variants, roles, statuses ও static configuration type-safe রাখতে এগুলো ব্যবহার করা যায়।

পরবর্তী Lesson — M01.07: `any`, `unknown`, `never`, `void` ও Type Narrowing Deep Dive। সেখানে কখন `any` এড়াতে হবে, `unknown`-কে কীভাবে নিরাপদে ব্যবহার করতে হয় এবং TypeScript কীভাবে runtime condition দেখে type narrow করে—বাস্তব code দিয়ে শিখব।

---
# M01.07 — `any`, `unknown`, `never`, `void` ও Type Narrowing Deep Dive

আজকের lesson-টি TypeScript-এর অন্যতম গুরুত্বপূর্ণ অংশ। বিশেষ করে React, Next.js, API integration এবং backend থেকে data নেওয়ার সময় এই বিষয়গুলো বারবার কাজে লাগবে।

আমরা শুধু type-এর definition শিখব না—কখন কোন type ব্যবহার করবে, কী ধরনের bug হতে পারে এবং কীভাবে সেগুলো এড়াবে, সেটিও বাস্তব code দিয়ে শিখব।

## আজকের Learning Roadmap

any — TypeScript-এর type safety কীভাবে দুর্বল করে

unknown — অজানা data নিরাপদে handle করা

void — যে function গুরুত্বপূর্ণ value return করে না

never — যে value কখনো স্বাভাবিকভাবে পাওয়া যায় না

Type Narrowing — condition দিয়ে type সংকুচিত করা

typeof, instanceof, in ও custom type guards

API response ও React-এর বাস্তব উদাহরণ

0 / 7 topics completed

## 1. `any` — TypeScript-এর Type Safety বন্ধ করার মতো

`any` অর্থ TypeScript-কে বলা, “এই value-এর type নিয়ে আপাতত পরীক্ষা কোরো না।”

JavaScript-এর মতো যেকোনো type-এর value assign করতে পারবে এবং TypeScript অনেক ভুল ধরবে না।

### Example 1: `any` কীভাবে কাজ করে

`src/main.ts` ফাইলে লেখো:

```
let data: any = "Hello TypeScript";

data = 100;
data = true;
data = { name: "Atiar" };
data = [10, 20, 30];

console.log(data);
```

সব assignment অনুমোদিত।

### Example 2: `any` কেন বিপজ্জনক?

```
let username: any = "Atiar";

console.log(username.toUpperCase()); // "ATIAR"

username = 100;

// Runtime error হতে পারে
console.log(username.toUpperCase());
```

TypeScript এখানে শেষ লাইনের ভুলটি ধরতে পারে না। কারণ `username`-এর type `any`।

এটি চালালে JavaScript runtime-এ error হবে, কারণ number-এর `toUpperCase()` method নেই।

### Example 3: `any` বনাম `string`

```
let a: any = "Hello";
a.toUpperCase(); // TypeScript অনুমোদন করে

let b: string = "Hello";
b.toUpperCase(); // ঠিক আছে

// b.toFixed(); // TypeScript error
```

`string` ব্যবহার করলে TypeScript কেবল string-এর বৈধ operation-গুলো অনুমোদন করে।

### কখন `any` ব্যবহার করবে?

সাধারণ application code-এ `any` এড়িয়ে চলবে। বিশেষ করে:

- API response handle করার সময়
- React props ও state-এর type লেখার সময়
- Function parameter ও return type নির্ধারণের সময়
- Error handling-এর সময়

পুরোনো JavaScript code ধাপে ধাপে TypeScript-এ আনার সময় বা কোনো library-এর type information অনুপস্থিত থাকলে সাময়িকভাবে `any` দেখা যেতে পারে। তবে সম্ভব হলে type নির্ধারণ বা `unknown` ব্যবহার করাই ভালো।

## 2. `unknown` — নিরাপদভাবে অজানা Data Handle করা

`unknown`-ও অজানা type-এর value বোঝায়। কিন্তু `any`-এর মতো সরাসরি যেকোনো operation করতে দেয় না।

এটাই `unknown`-এর সবচেয়ে বড় সুবিধা।

### Example 1: `unknown` দিয়ে শুরু

```
let data: unknown = "Hello TypeScript";

data = 100;
data = true;
data = { name: "Atiar" };

console.log(data);
```

এখানে যেকোনো type-এর value assign করা যায়।

কিন্তু নিচের code-টি দেখো:

```
let data: unknown = "Hello TypeScript";

// data.toUpperCase(); // Error
// data.toFixed();     // Error
```

TypeScript জানে না `data` বর্তমানে string, number, নাকি অন্য কিছু। তাই যাচাই ছাড়া operation করতে দেয় না।

### Example 2: `unknown`-কে নিরাপদে ব্যবহার করা

```
let data: unknown = "Hello TypeScript";

if (typeof data === "string") {
    console.log(data.toUpperCase());
}
```

Output:

```
HELLO TYPESCRIPT
```

`typeof data === "string"` condition-এর ভেতরে TypeScript নিশ্চিতভাবে জানে `data` একটি string।

এখানে `unknown` থেকে নিরাপদে `string`-এ narrow করা হয়েছে।

### Example 3: `unknown` এবং `any` তুলনা

### `any`

```
let value: any = "hello";
value.nonExistentMethod();
```

TypeScript ভুল operation-টিও অনুমোদন করতে পারে। Runtime-এ error হতে পারে।

### `unknown`

```
let value: unknown = "hello";

if (typeof value === "string") {
    console.log(value.toUpperCase());
}
```

প্রথমে type যাচাই, তারপর operation—এটাই নিরাপদ পদ্ধতি।

### 2.1 Function parameter-এ `unknown`

```
function printValue(value: unknown): void {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else if (typeof value === "number") {
        console.log(value.toFixed(2));
    } else {
        console.log("Unsupported value");
    }
}

printValue("atiar"); // ATIAR
printValue(25);     // 25.00
printValue(true);   // Unsupported value
```

এখানে function বিভিন্ন ধরনের input গ্রহণ করছে, কিন্তু যাচাই ছাড়া কোনো type-specific operation করছে না।

### 2.2 API বা JSON data-এর ক্ষেত্রে `unknown`

```
const rawData: unknown = JSON.parse(
    '{"name":"Atiar","age":25}'
);
```

এখানে `rawData`-এর type `unknown`, তাই সরাসরি `rawData.name` লেখা যাবে না।

তবে একটি গুরুত্বপূর্ণ বিষয়: `JSON.parse()`-এর standard TypeScript signature সাধারণত `any` return করে। এখানে variable-এ `unknown` annotation দেওয়ার ফলে আমরা value-টিকে পরবর্তী code-এ `unknown` হিসেবে handle করছি। এটি JSON-এর correctness যাচাই করে না।

বাস্তবে JSON-এর structure যাচাই করার জন্য type guard বা runtime validation দরকার।

## 3. Type Guard — Type যাচাই করার নিয়ম

Type Guard হলো এমন একটি condition বা check, যার মাধ্যমে TypeScript কোনো value-এর type সম্পর্কে আরও নির্দিষ্ট তথ্য পায়।

সবচেয়ে পরিচিত type guard:

- `typeof`
- `instanceof`
- `in`
- Custom type guard function

প্রথমে `typeof` দিয়ে শুরু করি।

### 3.1 `typeof` দিয়ে Narrowing

```
function formatValue(value: string | number): string {
    if (typeof value === "string") {
        return value.toUpperCase();
    }

    return value.toFixed(2);
}

console.log(formatValue("hello")); // HELLO
console.log(formatValue(12.5));   // 12.50
```

এখানে function parameter-এর type:

```
string | number
```

এটি union type—value string অথবা number হতে পারে।

কিন্তু:

```
if (typeof value === "string")
```

এই condition-এর ভেতরে type শুধু `string`।

অন্য branch-এ string বাদ পড়ে, তাই `value` হলো `number`।

এটাই Type Narrowing।

### 3.2 `typeof`-এর সাধারণ ফলাফল

| JavaScript expression   | ফলাফল         |
| ----------------------- | ------------- |
| `typeof "hello"`        | `"string"`    |
| `typeof 100`            | `"number"`    |
| `typeof true`           | `"boolean"`   |
| `typeof undefined`      | `"undefined"` |
| `typeof 10n`            | `"bigint"`    |
| `typeof Symbol()`       | `"symbol"`    |
| `typeof function () {}` | `"function"`  |

মনে রাখবে:

```
typeof null === "object"
```

এটি JavaScript-এর একটি পুরোনো আচরণ। তাই `typeof value === "object"` চেক করলেই value-টি সাধারণ object—এমন নিশ্চয়তা পাওয়া যায় না। `null`-এর জন্য আলাদা check দরকার।

## 4. `never` — যখন কোনো Value স্বাভাবিকভাবে পাওয়া যায় না

`never` হলো এমন type, যা কোনো value ধারণ করে না।

এটি সাধারণত দেখা যায়:

1. এমন function-এ যা কখনো স্বাভাবিকভাবে শেষ হয় না।
2. এমন function-এ যা সব সময় exception throw করে।
3. Exhaustive checking-এর ক্ষেত্রে, যখন union-এর সব possible case handle করা হয়েছে।

### Example 1: Error throw করা function

```
function throwError(message: string): never {
    throw new Error(message);
}
```

এই function `string`, `number` বা `undefined` return করে না। এটি exception throw করে, তাই স্বাভাবিকভাবে return-এ পৌঁছায় না।

### Example 2: Infinite loop

```
function runForever(): never {
    while (true) {
        // কাজ চলতেই থাকবে
    }
}
```

এই function স্বাভাবিকভাবে শেষ হবে না, তাই এর return type `never` হতে পারে।

### Example 3: `void` আর `never`-এর পার্থক্য

```
function logMessage(): void {
    console.log("Hello");
}

function fail(): never {
    throw new Error("Something went wrong");
}
```

`logMessage()` স্বাভাবিকভাবে শেষ হয়, কিন্তু কোনো meaningful return value দেয় না।

`fail()` স্বাভাবিকভাবে শেষ হয় না; exception throw করে।

অর্থাৎ:

- `void` → function স্বাভাবিকভাবে return করতে পারে, কিন্তু caller-এর জন্য return value নেই।
- `never` → function স্বাভাবিকভাবে return করে না।

### 4.1 Exhaustive Checking-এ `never`

এটি খুব গুরুত্বপূর্ণ একটি production pattern।

```
type Status = "pending" | "success" | "failed";

function getMessage(status: Status): string {
    switch (status) {
        case "pending":
            return "Please wait";

        case "success":
            return "Completed";

        case "failed":
            return "Something went wrong";

        default: {
            const exhaustiveCheck: never = status;
            return exhaustiveCheck;
        }
    }
}
```

এখন `Status`-এর সব case handle করা হয়েছে।

কিন্তু ধরো, নতুন status যোগ করলে:

```
type Status =
    | "pending"
    | "success"
    | "failed"
    | "cancelled";
```

এবার `switch`-এ `cancelled` handle করা হয়নি। ফলে `default` branch-এ `status`-এর type `never` হবে না, এবং `const exhaustiveCheck: never = status`-এ TypeScript error দেখাবে।

এটি তোমাকে নতুন case handle করতে মনে করিয়ে দেয়।

কেন দরকার? E-commerce order status, payment status, authentication state-এর মতো system-এ নতুন status যোগ হলে ভুলে যাওয়া branch compile-time-এ ধরা পড়ে।

## 5. `void` — Function Return Value-এর Type

`void` সাধারণত এমন function-এর return type বোঝায়, যার return value ব্যবহার করার জন্য দেওয়া হয় না।

### Example 1: Logging function

```
function greet(name: string): void {
    console.log(`Hello, ${name}`);
}

greet("Atiar");
```

এই function console-এ message দেখায়, কিন্তু কোনো meaningful value return করে না।

### Example 2: `void` function-এ return

```
function logAge(age: number): void {
    console.log(age);
    return;
}
```

এখানে খালি `return;` ব্যবহার করা যায়।

কিন্তু:

```
function logAge(age: number): void {
    console.log(age);

    // return age; // সাধারণত explicit void return type-এর সঙ্গে error
}
```

### 5.1 Callback-এ `void`

React-এ এটি প্রায়ই দেখা যায়।

```
type SaveButtonProps = {
    onSave: () => void;
};

function SaveButton({ onSave }: SaveButtonProps) {
    return <button onClick={onSave}>Save</button>;
}
```

এখানে `onSave: () => void` মানে callback-এর return value ব্যবহার করা হবে না।

React-এর event handler-এও এই ধরনের typing প্রচলিত:

```
<button onClick={() => console.log("Clicked")}>
    Click
</button>
```

একটি সূক্ষ্ম বিষয়: TypeScript-এ `() => void`-এর সঙ্গে এমন callback-ও assign করা যেতে পারে, যা আসলে value return করে; ওই value উপেক্ষা করা হয়। তাই `void`-কে “function কোনো অবস্থাতেই value return করতে পারবে না”—এভাবে ব্যাখ্যা করা পুরোপুরি সঠিক নয়। এটি মূলত caller return value ব্যবহার করবে না—সেই contract বোঝায়।

## 6. `void` বনাম `never` বনাম `undefined`

এই তিনটি এক নয়।

```
function first(): void {
    console.log("Hello");
}

function second(): never {
    throw new Error("Failed");
}

function third(): undefined {
    return undefined;
}
```

| Type        | অর্থ                                                        |
| ----------- | ----------------------------------------------------------- |
| `void`      | return value ব্যবহার করার জন্য দেওয়া হয় না                |
| `never`     | কোনো value return হয় না; function স্বাভাবিকভাবে শেষ হয় না |
| `undefined` | নির্দিষ্ট value হলো `undefined`                             |

`undefined` একটি JavaScript value। `never` হলো এমন type যা কোনো value-ই ধারণ করতে পারে না।

## 7. `instanceof` দিয়ে Type Narrowing

যখন জানতে চাও কোনো value নির্দিষ্ট class-এর instance কি না, তখন `instanceof` ব্যবহার করা যায়।

```
class Dog {
    bark(): void {
        console.log("Woof!");
    }
}

class Cat {
    meow(): void {
        console.log("Meow!");
    }
}

function makeSound(animal: Dog | Cat): void {
    if (animal instanceof Dog) {
        animal.bark();
    } else {
        animal.meow();
    }
}

makeSound(new Dog());
makeSound(new Cat());
```

এখানে:

```
animal instanceof Dog
```

condition-এর ভেতরে TypeScript `animal`-কে `Dog` হিসেবে narrow করে।

অন্য branch-এ `Cat` থাকে।

সতর্কতা: `instanceof` সাধারণত class instance-এর জন্য উপযোগী। JSON থেকে আসা plain object সরাসরি `Dog` বা `Cat` instance হয় না।

## 8. `in` Operator দিয়ে Object Narrowing

ধরো, দুটি object type আছে। একটির `email` property আছে, অন্যটির `phone` property আছে।

```
type EmailContact = {
    name: string;
    email: string;
};

type PhoneContact = {
    name: string;
    phone: string;
};

function contactUser(contact: EmailContact | PhoneContact): void {
    if ("email" in contact) {
        console.log(`Email: ${contact.email}`);
    } else {
        console.log(`Phone: ${contact.phone}`);
    }
}
```

এখানে:

```
"email" in contact
```

condition true হলে TypeScript জানে object-এ `email` property আছে এবং union-এর মধ্যে `EmailContact` branch-টি প্রযোজ্য।

এটি API data, React component props এবং বিভিন্ন object structure নিয়ে কাজ করার সময় উপকারী।

## 9. Custom Type Guard — নিজের Type Check Function

কখনো `typeof` যথেষ্ট নয়। যেমন, একটি object সত্যিই `User` structure অনুসরণ করে কি না তা পরীক্ষা করতে হবে।

```
type User = {
    id: number;
    name: string;
};

function isUser(value: unknown): value is User {
    if (
        typeof value !== "object" ||
        value === null
    ) {
        return false;
    }

    if (!("id" in value) || !("name" in value)) {
        return false;
    }

    return (
        typeof value.id === "number" &&
        typeof value.name === "string"
    );
}
```

এখানে `value is User` হলো type predicate। এটি TypeScript-কে জানায় যে function `true` return করলে value-টিকে `User` হিসেবে ব্যবহার করা যাবে।

ব্যবহার:

```
const data: unknown = {
    id: 1,
    name: "Atiar"
};

if (isUser(data)) {
    console.log(data.name.toUpperCase());
}
```

Output:

```
ATIAR
```

এখানে গুরুত্বপূর্ণ বিষয়: custom type guard-এর body-তে সত্যিই সব প্রয়োজনীয় property ও type যাচাই করতে হবে। শুধু `return true` লিখলে TypeScript বিশ্বাস করতে পারে, কিন্তু data বাস্তবে ভুল হলে runtime bug হতে পারে।

এই উদাহরণটি একটি simple object যাচাই করে। Nested object বা জটিল API response-এর ক্ষেত্রে আরও পূর্ণাঙ্গ validation প্রয়োজন হতে পারে।

## 10. বাস্তব Project Example — API Response Handle করা

ধরো, তোমার backend থেকে user data আসবে। কিন্তু response error, `null` অথবা ভুল structure-এ আসতে পারে।

আমরা `unknown` দিয়ে শুরু করব, তারপর যাচাই করব।

`src/main.ts`:

```
type User = {
    id: number;
    name: string;
    email: string;
};

function isUser(value: unknown): value is User {
    if (
        typeof value !== "object" ||
        value === null
    ) {
        return false;
    }

    if (
        !("id" in value) ||
        !("name" in value) ||
        !("email" in value)
    ) {
        return false;
    }

    return (
        typeof value.id === "number" &&
        typeof value.name === "string" &&
        typeof value.email === "string"
    );
}

function displayUser(data: unknown): void {
    if (isUser(data)) {
        console.log(`Name: ${data.name}`);
        console.log(`Email: ${data.email}`);
    } else {
        console.log("Invalid user data");
    }
}

displayUser({
    id: 1,
    name: "Atiar",
    email: "atiar@example.com"
});

displayUser({
    id: "wrong-id",
    name: "Rahim",
    email: "rahim@example.com"
});
```

Expected output:

```
Name: Atiar
Email: atiar@example.com
Invalid user data
```

এখানে `unknown` দিয়ে শুরু করে `isUser()`-এর মাধ্যমে structure যাচাই করা হয়েছে।

এই approach-টি API integration-এর ভিত্তি তৈরি করে। বড় project-এ Zod-এর মতো runtime validation library ব্যবহার করেও একই কাজ করা যায়।

## 11. React-এ `unknown` ও Type Narrowing

ধরো, একটি component-এর কাছে data এসেছে, কিন্তু data-এর type আগে থেকে নিশ্চিত নয়।

```
type User = {
    id: number;
    name: string;
};

function isUser(value: unknown): value is User {
    if (typeof value !== "object" || value === null) {
        return false;
    }

    if (!("id" in value) || !("name" in value)) {
        return false;
    }

    return (
        typeof value.id === "number" &&
        typeof value.name === "string"
    );
}

type UserInfoProps = {
    data: unknown;
};

function UserInfo({ data }: UserInfoProps) {
    if (!isUser(data)) {
        return <p>Invalid user data</p>;
    }

    return (
        <section>
            <h2>{data.name}</h2>
            <p>User ID: {data.id}</p>
        </section>
    );
}
```

এখানে component-এর prop হলো `unknown`। `isUser()` সফল হলে তবেই user-এর property render করা হচ্ছে।

তবে সাধারণ application-এ যদি parent component ইতিমধ্যেই validated `User` data পাঠায়, তাহলে prop-কে `User` type দেওয়াই বেশি সরল:

```
type UserInfoProps = {
    user: User;
};
```

ভালো design: Data যে boundary-তে আসে সেখানে validation করো, এরপর component-এ validated type পাঠাও।

## 12. `any`, `unknown`, `void`, `never` — একসঙ্গে তুলনা

### `any`

সতর্কভাবে ব্যবহার করো

TypeScript-এর type checking অনেকটাই এড়িয়ে যায়।

### `unknown`

অজানা input-এর জন্য ভালো

Value ব্যবহার করার আগে যাচাই করতে হয়।

### `void`

Function-এর return value caller-এর জন্য গুরুত্বপূর্ণ নয়।

### `never`

কোনো value-ই এই type-এর হতে পারে না; exhaustive checking ও non-returning function-এ কাজে লাগে।

| Type      | সাধারণ ব্যবহার                                      |
| --------- | --------------------------------------------------- |
| `any`     | Legacy code বা সাময়িক escape hatch                 |
| `unknown` | অজানা input, error object, unvalidated data         |
| `void`    | Logging, event handler, side-effect function        |
| `never`   | Exception, infinite loop, exhaustive union checking |

## 13. Practice Tasks

নিজে code লিখে অনুশীলন করো।

Task 1 — any

একটি any variable তৈরি করো। string, number ও boolean assign করো। তারপর ভুল method call করলে TypeScript কী বলে দেখো।

Task 2 — unknown

একটি unknown variable-এ number রাখো। typeof দিয়ে যাচাই করে toFixed() ব্যবহার করো।

Task 3 — void

একটি greet function লেখো, যা নাম নেবে ও message console-এ দেখাবে।

Task 4 — never

একটি fail function লেখো, যা error throw করে এবং return type never হবে।

Task 5 — Narrowing

string | number parameter নাও। string হলে uppercase, number হলে toFixed() return করো।

Task 6 — Custom Guard

একটি Product type বানাও (id number, name string)। unknown data-কে Product হিসেবে যাচাই করো।

Task 7 — Exhaustive Check

"pending" | "paid" | "cancelled" status নিয়ে switch লিখো। একটি case বাদ দিয়ে TypeScript error দেখো।

0 / 7 tasks completed

## 14. Quick Quiz

1\. কোন type-এ যাচাই ছাড়া property access করতে TypeScript বাধা দেয়?

any

unknown

string

2\. কোন function return type স্বাভাবিকভাবে শেষ না হওয়া function-এর জন্য উপযুক্ত?

void

never

undefined

3\. \`typeof value === 'string'\` কী করে?

Runtime value-কে number বানায়

Type narrowing করতে সাহায্য করে

Variable readonly করে

4\. \`value is User\` কী বোঝায়?

Custom type predicate

Class declaration

Object freeze

5\. \`void\`-এর সাধারণ ব্যবহার কোনটি?

Function-এর return value ব্যবহার করা হয় না

সব সময় error throw করা

যেকোনো type-এর value

## Lesson Summary

আজকের সবচেয়ে গুরুত্বপূর্ণ বিষয়গুলো:

1. `any` type checking এড়িয়ে যায়—অকারণে ব্যবহার করবে না।
2. `unknown` অজানা data-কে নিরাপদে handle করতে সাহায্য করে।
3. `void` function-এর return value ব্যবহার না করার contract বোঝায়।
4. `never` non-returning function ও exhaustive checking-এ কাজে লাগে।
5. `typeof`, `instanceof` ও `in` দিয়ে type narrow করা যায়।
6. Custom type guard ব্যবহার করে complex object-এর type যাচাই করা যায়।
7. API data-এর জন্য TypeScript type declaration-এর পাশাপাশি runtime validation-ও প্রয়োজন হতে পারে।

পরবর্তী Lesson — M01.08: TypeScript Functions Deep Dive। সেখানে optional parameters, default parameters, rest parameters, function types, callback typing, overloads এবং React event handler-এর type বিস্তারিত শিখব।


----

# M01.08 — TypeScript Functions Deep Dive

এই লেসনে আমরা TypeScript-এর function একদম বেসিক থেকে React-এর বাস্তব ব্যবহার পর্যন্ত শিখব। বিশেষ করে, function-এর parameter ও return type কীভাবে নির্ধারণ করতে হয়, callback কীভাবে type করতে হয় এবং overload কখন ব্যবহার করতে হয়, সেগুলো বুঝব।

## এই লেসনে যা শিখবে

1\. Function parameter ও return type

2\. Optional ও default parameters

3\. Rest parameters

4\. Function type ও type alias

5\. Callback function typing

6\. Function overloads

7\. React event handler-এর type

## 1. Function parameter এবং return type

JavaScript-এ সাধারণ function:

```
function add(a, b) {
    return a + b;
}

console.log(add(10, 20));
```

সমস্যা হলো, `a` এবং `b`-তে কী ধরনের value পাঠাতে হবে, সেটা স্পষ্ট নয়।

TypeScript-এ আমরা parameter ও return type নির্দিষ্ট করতে পারি।

```
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(10, 20)); // 30
```

এখানে:

- `a: number` — প্রথম parameter অবশ্যই number হবে।
- `b: number` — দ্বিতীয় parameter-ও number হবে।
- `: number` — function-এর return type number।

এখন ভুল value পাঠালে TypeScript error দেখাবে:

```
add(10, 20);       // ঠিক
add("10", "20");   // TypeScript error
```

### Return type কি সব সময় লিখতে হবে?

না। TypeScript অনেক সময় function-এর return type নিজেই infer করতে পারে।

```
function multiply(a: number, b: number) {
    return a * b;
}
```

TypeScript বুঝবে যে `multiply()` একটি `number` return করে।

তবে public API, জটিল business logic এবং reusable function-এর ক্ষেত্রে return type স্পষ্ট করে লেখা অনেক সময় সুবিধাজনক।

### একাধিক ধরনের return value

```
function getUserName(id: number): string {
    return `User-${id}`;
}

function isAdult(age: number): boolean {
    return age >= 18;
}

function printMessage(message: string): void {
    console.log(message);
}
```

`void` এখানে বোঝায়, function-এর return value ব্যবহার করার উদ্দেশ্য নেই।

## 2. Optional parameters — `?`

ধরা যাক, কোনো user-এর নাম আবশ্যক, কিন্তু তার email ঐচ্ছিক।

```
function createUser(
    name: string,
    email?: string
): string {
    if (email) {
        return `${name} — ${email}`;
    }

    return name;
}

console.log(createUser("Rahim"));
console.log(createUser("Karim", "karim@example.com"));
```

এখানে `email?: string` মানে email দেওয়া যেতে পারে, আবার নাও দেওয়া যেতে পারে।

গুরুত্বপূর্ণ নিয়ম

Optional parameter-এর পরে required parameter রাখা যায় না।

```
// ভুল
function example(a?: string, b: number) {}
```

এর পরিবর্তে required parameter আগে রাখো:

```
// ঠিক
function example(b: number, a?: string) {}
```

Optional parameter-এর type ব্যবহারের সময় `undefined`-এর সম্ভাবনাও মাথায় রাখতে হবে।

```
function greet(name?: string): string {
    return name ? `Hello, ${name}` : "Hello, Guest";
}
```

`greet()` এবং `greet("Atiar")` — দুইভাবেই call করা যাবে।

## 3. Default parameters

Optional parameter-এ value না দিলে সেটি `undefined` হতে পারে। Default parameter ব্যবহার করলে value না দেওয়ার ক্ষেত্রে নির্দিষ্ট default value পাওয়া যায়।

```
function greet(name: string = "Guest"): string {
    return `Hello, ${name}`;
}

console.log(greet());         // Hello, Guest
console.log(greet("Atiar"));  // Hello, Atiar
```

Default parameter-এর type TypeScript সাধারণত নিজেই infer করে।

আরেকটি উদাহরণ:

```
function calculatePrice(
    price: number,
    quantity: number = 1
): number {
    return price * quantity;
}

console.log(calculatePrice(500));    // 500
console.log(calculatePrice(500, 3));  // 1500
```

এখানে `quantity` না দিলে `1` ধরা হবে।

Optional বনাম Default

| বিষয়                     | Optional `?`         | Default `=`              |
| ------------------------- | -------------------- | ------------------------ |
| উদাহরণ                    | `name?: string`      | `name = "Guest"`         |
| Argument বাদ দেওয়া যায়? | হ্যাঁ                | হ্যাঁ                    |
| বাদ দিলে কী হয়?          | `undefined`          | Default value            |
| সাধারণ ব্যবহার            | তথ্যটি সত্যিই ঐচ্ছিক | নির্দিষ্ট fallback দরকার |

একটি গুরুত্বপূর্ণ বিষয়: default parameter-এর পরে থাকা parameter-ও বাদ দিতে চাইলে সেটিকে optional করতে হতে পারে অথবা argument হিসেবে `undefined` দিতে হতে পারে।

```
function formatPrice(price: number, currency: string = "BDT") {
    return `${currency} ${price}`;
}

formatPrice(500);             // BDT 500
formatPrice(500, "USD");      // USD 500
formatPrice(500, undefined);  // BDT 500
```

## 4. Rest parameters — `...args`

কখনো function-এ কতগুলো argument আসবে, তা আগে থেকে জানা থাকে না। যেমন, অনেকগুলো number যোগ করতে হবে।

প্রথমে সাধারণ পদ্ধতি:

```
function addThree(a: number, b: number, c: number): number {
    return a + b + c;
}

console.log(addThree(10, 20, 30)); // 60
```

কিন্তু ১০টি বা ২০টি number যোগ করতে হলে কী করবে?

Rest parameter ব্যবহার করবে।

```
function addAll(...numbers: number[]): number {
    return numbers.reduce((total, number) => total + number, 0);
}

console.log(addAll(10, 20));          // 30
console.log(addAll(10, 20, 30));      // 60
console.log(addAll(1, 2, 3, 4, 5));  // 15
console.log(addAll());                // 0
```

ব্যাখ্যা:

- `...numbers` অনেকগুলো argument সংগ্রহ করে একটি array বানায়।
- `number[]` মানে array-এর প্রতিটি element number।
- `reduce()` array-এর সব number যোগ করে।

Rest parameter অবশ্যই parameter list-এর শেষে থাকতে হবে।

```
function logMessages(prefix: string, ...messages: string[]): void {
    for (const message of messages) {
        console.log(`${prefix}: ${message}`);
    }
}

logMessages("INFO", "Server started", "Database connected");
```

আউটপুট:

```
INFO: Server started
INFO: Database connected
```

মনে রাখবে: `...` একাধিক argument সংগ্রহ করতে পারে, কিন্তু TypeScript-এ তার type ঠিক করে দেওয়া উচিত।

## 5. Function type এবং type alias

এবার এমন একটি বিষয় শিখি, যেটি React-এ খুব কাজে লাগবে।

ধরা যাক, তোমার একটি function আছে:

```
function add(a: number, b: number): number {
    return a + b;
}
```

তুমি চাও, অন্য কোনো function-ও একই নিয়ম মেনে চলুক। অর্থাৎ, দুটি number নেবে এবং number return করবে।

Function type এভাবে লেখা যায়:

```
let calculate: (a: number, b: number) => number;

calculate = (a, b) => a + b;

console.log(calculate(10, 20)); // 30
```

এখানে `(a: number, b: number) => number` হলো function type।

এটি JavaScript-এর arrow function-এর মতো দেখতে হলেও, এখানে এটি function-এর type বর্ণনা করছে, function-এর implementation নয়।

### Type alias দিয়ে function type

একই function type বারবার ব্যবহার করতে হলে `type` alias তৈরি করা যায়।

```
type MathOperation = (a: number, b: number) => number;

const add: MathOperation = (a, b) => a + b;

const subtract: MathOperation = (a, b) => a - b;

const multiply: MathOperation = (a, b) => a * b;

console.log(add(10, 5));       // 15
console.log(subtract(10, 5));  // 5
console.log(multiply(10, 5));  // 50
```

এখানে `MathOperation` একটি reusable function type।

কোথায় কাজে লাগবে?

- একই নিয়মের অনেক function তৈরি করতে।
- কোনো function-কে অন্য function-এর argument হিসেবে পাঠাতে।
- React component-এর callback prop-এর type নির্ধারণ করতে।
- API response processing বা business logic-এর reusable function তৈরি করতে।

### Function type-এর মধ্যে optional ও default parameters

```
type Greeting = (name?: string) => string;

const greet: Greeting = (name) => {
    return `Hello, ${name ?? "Guest"}`;
};

console.log(greet());
console.log(greet("Atiar"));
```

এখানে function type-এ optional parameter ঘোষণা করা হয়েছে। Implementation-এও সেটি optional হিসেবেই handle করতে হবে।

## 6. Callback function typing

Callback হলো এমন একটি function, যেটি অন্য একটি function-এর কাছে argument হিসেবে পাঠানো হয়।

JavaScript উদাহরণ:

```
function processNumber(number, callback) {
    return callback(number);
}

const result = processNumber(5, (n) => n * 2);

console.log(result); // 10
```

TypeScript-এ callback-এর type নির্ধারণ করি।

```
function processNumber(
    number: number,
    callback: (value: number) => number
): number {
    return callback(number);
}

const result = processNumber(5, (n) => n * 2);

console.log(result); // 10
```

এখানে `callback: (value: number) => number` মানে callback একটি number নেবে এবং number return করবে।

TypeScript `n`-এর type নিজেই বুঝতে পারে। একে contextual typing বলা হয়।

### Callback-এর return value দরকার না হলে

```
function runTask(
    taskName: string,
    callback: (message: string) => void
): void {
    callback(`Task started: ${taskName}`);
}

runTask("Data Import", (message) => {
    console.log(message);
});
```

এখানে callback-এর return value ব্যবহার করার দরকার নেই, তাই return type `void`।

একটি সূক্ষ্ম বিষয়: TypeScript-এ `() => void` ধরনের callback-এ এমন function-ও গ্রহণ করা হতে পারে, যেটি বাস্তবে কোনো value return করে। `void` এখানে caller-এর দৃষ্টিকোণ থেকে return value ব্যবহার না করার অর্থ বোঝায়।

### বাস্তব উদাহরণ: Array callback

```
const prices: number[] = [100, 250, 400];

const discountedPrices = prices.map((price) => price * 0.9);

console.log(discountedPrices); // [90, 225, 360]
```

এখানে `map()`-এর callback-এর `price`-এর type `number`। Array-এর type থেকে TypeScript এটি বুঝেছে।

### Callback type alias

```
type SuccessCallback = (message: string) => void;

function saveData(callback: SuccessCallback): void {
    // এখানে বাস্তব save operation হতে পারে
    callback("Data saved successfully");
}

saveData((message) => {
    console.log(message);
});
```

এভাবে callback type আলাদা করে রাখলে বড় project-এ কোড পড়া এবং পুনরায় ব্যবহার করা সহজ হয়।

## 7. Function overloads

কিছু function-কে বিভিন্ন ধরনের input দিতে চাই, এবং input-এর type অনুযায়ী return type-ও আলাদা হতে পারে। এমন ক্ষেত্রে overload কাজে আসে।

ধরা যাক, একটি function number-এর জন্য number এবং string-এর জন্য string return করবে।

```
function double(value: number): number;
function double(value: string): string;

function double(value: number | string): number | string {
    if (typeof value === "number") {
        return value * 2;
    }

    return value + value;
}

const numberResult = double(10);       // number
const stringResult = double("Hi");     // string

console.log(numberResult); // 20
console.log(stringResult); // HiHi
```

কী ঘটেছে?

1. প্রথম দুটি function declaration হলো overload signatures।
2. তৃতীয় declaration-এ function-এর বাস্তব implementation আছে।
3. Implementation-এর parameter union type ব্যবহার করেছে।
4. `typeof` দিয়ে input-এর type যাচাই করা হয়েছে।

Overload ব্যবহার করলে caller-এর input অনুযায়ী TypeScript আরও নির্দিষ্ট return type বুঝতে পারে।

```
const result = double(10);
// result-এর type: number
```

### Overload কখন দরকার?

যখন একই function বিভিন্ন ধরনের input গ্রহণ করে এবং input অনুযায়ী আলাদা return type বা আচরণ নির্ধারণ করতে চাও, তখন overload কার্যকর।

কিন্তু শুধু number অথবা string গ্রহণ করলেই overload বাধ্যতামূলক নয়। সহজ ক্ষেত্রে union type যথেষ্ট হতে পারে।

```
function printValue(value: string | number): void {
    console.log(value);
}

printValue("Hello");
printValue(100);
```

মনে রাখবে: Overload signature-এ শুধু declaration থাকে। Implementation signature-এ function body থাকে। Overload signatures caller-এর কাছে কোন কোন call বৈধ, তা নির্ধারণ করে।

## 8. Arrow functions এবং function typing

React-এ arrow function অনেক বেশি ব্যবহার করবে। তাই এটি ভালোভাবে বোঝা জরুরি।

### সাধারণ function

```
function square(number: number): number {
    return number * number;
}
```

### Arrow function

```
const square = (number: number): number => {
    return number * number;
};
```

### Short arrow function

```
const square = (number: number): number => number * number;
```

তিনটিই একই কাজ করে।

যদি function-এর type আগে থেকে নির্ধারণ করা থাকে, তাহলে parameter type বারবার লিখতে হয় না।

```
type Calculator = (a: number, b: number) => number;

const add: Calculator = (a, b) => a + b;
```

এখানে `a` এবং `b`-এর type TypeScript infer করেছে।

## 9. React event handler-এর type

এখন React-এ আসি। TypeScript ব্যবহার করে React component বানানোর সময় event handler-এর type জানা খুব গুরুত্বপূর্ণ।

### 9.1 Button click event

একটি `Button.tsx` ফাইল তৈরি করো:

```
import type { MouseEvent } from "react";

function Button() {
    const handleClick = (
        event: MouseEvent<HTMLButtonElement>
    ): void => {
        console.log("Button clicked!");
        console.log(event.currentTarget);
    };

    return (
        <button onClick={handleClick}>
            Click Me
        </button>
    );
}

export default Button;
```

ব্যাখ্যা:

- `MouseEvent` হলো React-এর mouse event type।
- `HTMLButtonElement` বোঝায় event-টি একটি HTML button থেকে এসেছে।
- `event.currentTarget` হলো যে button-এর handler চলছে।
- `onClick={handleClick}`-এ function-টি পাঠানো হচ্ছে; এখানে `handleClick()` লিখলে render-এর সময় function call হয়ে যাবে।

React event-এর ক্ষেত্রে event type নির্দিষ্ট করার একটি সাধারণ pattern হলো:

```
MouseEvent<HTMLButtonElement>
```

### 9.2 Input change event

`InputExample.tsx`:

```
import { useState } from "react";
import type { ChangeEvent } from "react";

function InputExample() {
    const [name, setName] = useState<string>("");

    const handleChange = (
        event: ChangeEvent<HTMLInputElement>
    ): void => {
        setName(event.currentTarget.value);
    };

    return (
        <div>
            <input
                type="text"
                value={name}
                onChange={handleChange}
                placeholder="Enter your name"
            />

            <p>Your name: {name}</p>
        </div>
    );
}

export default InputExample;
```

এখানে `ChangeEvent<HTMLInputElement>` বোঝায় event-টি HTML input থেকে এসেছে।

একই ধরনের event type আরও আছে:

| Element  | React event type                   |
| -------- | ---------------------------------- |
| Button   | `MouseEvent<HTMLButtonElement>`    |
| Input    | `ChangeEvent<HTMLInputElement>`    |
| Textarea | `ChangeEvent<HTMLTextAreaElement>` |
| Form     | `FormEvent<HTMLFormElement>`       |
| Select   | `ChangeEvent<HTMLSelectElement>`   |

প্রয়োজন অনুযায়ী `import type` ব্যবহার করবে।

### 9.3 Form submit event

```
import type { FormEvent } from "react";

function LoginForm() {
    const handleSubmit = (
        event: FormEvent<HTMLFormElement>
    ): void => {
        event.preventDefault();
        console.log("Form submitted");
    };

    return (
        <form onSubmit={handleSubmit}>
            <input type="email" placeholder="Email" />
            <button type="submit">Login</button>
        </form>
    );
}

export default LoginForm;
```

`event.preventDefault()` browser-এর form submit-এর default page reload আচরণ বন্ধ করে। এরপর তুমি নিজের submit logic চালাতে পারবে।

### 9.4 React-এ কি সব সময় event type লিখতে হবে?

না। JSX-এর event prop-এ সরাসরি inline function লিখলে TypeScript সাধারণত contextual typing-এর মাধ্যমে event-এর type infer করে।

```
function SearchBox() {
    return (
        <input
            onChange={(event) => {
                console.log(event.currentTarget.value);
            }}
        />
    );
}

export default SearchBox;
```

কিন্তু handler আলাদা করে লিখলে, বিশেষ করে reusable handler তৈরি করলে, explicit event type লেখা উপকারী।

```
import type { ChangeEvent } from "react";

const handleChange = (
    event: ChangeEvent<HTMLInputElement>
): void => {
    console.log(event.currentTarget.value);
};
```

## 10. Parent থেকে Child-এ callback পাঠানো

তুমি React-এ parent component থেকে child component-এ function পাঠাতে পারবে। Child সেই function call করলে parent-এর logic চলবে।

`Child.tsx`:

```
type ChildProps = {
    onSave: (message: string) => void;
};

function Child({ onSave }: ChildProps) {
    return (
        <button onClick={() => onSave("Data saved")}>
            Save
        </button>
    );
}

export default Child;
```

`Parent.tsx`:

```
import Child from "./Child";

function Parent() {
    const handleSave = (message: string): void => {
        console.log(message);
    };

    return (
        <div>
            <h2>Parent Component</h2>
            <Child onSave={handleSave} />
        </div>
    );
}

export default Parent;
```

এখানে গুরুত্বপূর্ণ অংশটি হলো:

```
type ChildProps = {
    onSave: (message: string) => void;
};
```

অর্থাৎ, `onSave` একটি function prop, যা একটি string গ্রহণ করে এবং যার return value ব্যবহার করা হবে না।

এই একই pattern তুমি `onDelete`, `onEdit`, `onToggle` এবং parent state পরিবর্তনের callback পাঠাতেও ব্যবহার করতে পারবে।

## 11. সব বিষয় একসঙ্গে — runnable TypeScript example

তোমার আগের `typescript-course` project-এর `src/main.ts` ফাইলে নিচের কোডটি চালিয়ে দেখো।

```

type User = {
    id: number;
    name: string;
    email?: string;
};

type Formatter = (user: User) => string;

function createUser(
    name: string,
    email: string = "not-provided@example.com"
): User {
    return {
        id: Math.floor(Math.random() * 1000),
        name,
        email,
    };
}

function sumAll(...numbers: number[]): number {
    return numbers.reduce((sum, value) => sum + value, 0);
}

function processValue(
    value: number,
    callback: (value: number) => number
): number {
    return callback(value);
}

const formatUser: Formatter = (user) => {
    return `${user.name} (${user.email ?? "No email"})`;
};

function double(value: number): number;
function double(value: string): string;
function double(value: number | string): number | string {
    if (typeof value === "number") {
        return value * 2;
    }

    return value + value;
}

const user = createUser("Atiar");
const total = sumAll(10, 20, 30);
const processed = processValue(5, (value) => value * 3);

console.log(formatUser(user));
console.log("Total:", total);
console.log("Processed:", processed);
console.log("Double number:", double(10));
console.log("Double string:", double("TS"));

```

চালানোর জন্য:

```
npm run dev
```

তোমার project-এ `dev` script যদি আগের মতো `tsx watch src/main.ts` সেট করা থাকে, তাহলে output দেখতে পাবে। চাইলে `npm run typecheck` চালিয়ে type checking-ও করতে পারো।

## 12. Practice tasks

নিজে কোড লিখে অনুশীলন করো। প্রথমে সমাধান না দেখে চেষ্টা করবে।

### Practice checklist

0 / 7 completed

Task 1 — Greeting

একটি greet function তৈরি করো। name হবে string, আর greeting হবে optional string। greeting না দিলে 'Hello' ব্যবহার করবে।

Task 2 — Default parameter

calculateDiscount(price, discountPercent = 10) তৈরি করো। discount বাদ দিলে 10% ছাড় দিতে হবে।

Task 3 — Rest parameters

findAverage(...numbers: number[]) তৈরি করো, যা সব number-এর average return করবে। খালি array হলে কী return করবে, সেটিও ঠিক করো।

Task 4 — Function type

type StringTransformer = (value: string) => string তৈরি করে uppercase ও lowercase transformer লেখো।

Task 5 — Callback

processText(text, callback) function তৈরি করো, যেখানে callback একটি string গ্রহণ করে transformed string return করবে।

Task 6 — Overload

convert(value: number): string এবং convert(value: string): number overload তৈরি করো। বাস্তব conversion logic নিজে ঠিক করো।

Task 7 — React

একটি input ও button তৈরি করো। input-এর text state-এ রাখবে, আর button click করলে সেই text console-এ দেখাবে। Event type স্পষ্টভাবে লেখার চেষ্টা করো।

## 13. Quiz — নিজের জ্ঞান যাচাই করো

1\. \`function greet(name?: string)\`-এ \`name?\` কী বোঝায়?

name অবশ্যই দিতে হবে

name ঐচ্ছিক

name শুধু number হতে পারে

2\. \`function add(...nums: number[])\`-এ \`nums\` কী?

একটি number

একটি number array

একটি string

3\. \`(value: string) => number\` কী বোঝায়?

string return করে

number গ্রহণ করে

string গ্রহণ করে number return করে

4\. React input-এর \`onChange\` event-এর উপযুক্ত type কোনটি?

MouseEvent\<HTMLButtonElement>

ChangeEvent\<HTMLInputElement>

FormEvent\<HTMLFormElement>

5\. Function overload-এর মূল সুবিধা কী?

সব type error বন্ধ করা

ভিন্ন call signature অনুযায়ী নির্দিষ্ট type দেওয়া

Function-কে স্বয়ংক্রিয়ভাবে async করা

উত্তর যাচাই করো

## এই লেসনের মূল কথা

- `?` দিয়ে optional parameter, `=` দিয়ে default value নির্ধারণ করা যায়।
- `...args: number[]` দিয়ে একাধিক argument গ্রহণ করা যায়।
- Function type ও type alias দিয়ে reusable function contract তৈরি করা যায়।
- Callback typing React-এর parent-child communication-এ গুরুত্বপূর্ণ।
- Overload দিয়ে বিভিন্ন call signature-এর জন্য নির্দিষ্ট type প্রকাশ করা যায়।
- React event handler-এ event type নির্দিষ্ট করা যায়; inline handler-এ TypeScript প্রায়ই নিজেই infer করে।

পরবর্তী লেসন — M01.09: TypeScript Objects Deep Dive। সেখানে object type, optional ও readonly property, nested object, excess property checking এবং `type` বনাম `interface` আরও গভীরভাবে শিখব।

---
# M01.09 — TypeScript Objects Deep Dive

আজ আমরা TypeScript-এর Object Type গভীরভাবে শিখব। React ও Next.js-এ component props, API response, user profile, product data এবং configuration object-এর type নির্ধারণ করতে এই বিষয়গুলো খুব কাজে লাগবে।

## এই লেসনে যা শিখবে

- Object type এবং type annotation
- Optional property (`?`)
- Readonly property (`readonly`)
- Nested object এবং object-এর array
- Excess property checking
- `type` বনাম `interface`
- `interface` extension এবং type composition
- React props-এ object type-এর ব্যবহার

## 1. Object type কী?

JavaScript-এ object দিয়ে একাধিক সম্পর্কিত তথ্য একসঙ্গে রাখা যায়।

```
const user = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com",
    age: 25
};
```

TypeScript-এ object-এর property এবং তাদের type নির্দিষ্ট করা যায়।

```
const user: {
    id: number;
    name: string;
    email: string;
    age: number;
} = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com",
    age: 25
};

console.log(user.name);
```

এখানে TypeScript নিশ্চিত করে যে:

- `id` একটি number।
- `name` একটি string।
- `email` একটি string।
- `age` একটি number।

যেমন, `age: "twenty-five"` দিলে type error হবে।

### Object type বারবার লিখলে সমস্যা কী?

ধরা যাক, তোমার application-এ অনেক জায়গায় `User` object ব্যবহার হচ্ছে। প্রতিবার একই object structure লিখলে code বড় হবে এবং পরিবর্তন করা কঠিন হবে।

এজন্য আমরা `type` alias অথবা `interface` ব্যবহার করি।

## 2. `type` alias দিয়ে Object তৈরি

```
type User = {
    id: number;
    name: string;
    email: string;
    age: number;
};

const user1: User = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com",
    age: 25
};

const user2: User = {
    id: 2,
    name: "Rahim",
    email: "rahim@example.com",
    age: 28
};
```

এখানে `User` হলো object type-এর একটি নাম।

এখন যেকোনো জায়গায় `User` লিখলে TypeScript ওই structure বুঝতে পারবে।

```
function displayUser(user: User): void {
    console.log(user.name);
    console.log(user.email);
}

displayUser(user1);
```

বাস্তব প্রয়োগ: Django REST Framework API থেকে user data নিয়ে React component-এ দেখানোর সময় এমন type ব্যবহার করতে পারো।

## 3. Optional property — `?`

সব user-এর সব তথ্য থাকা বাধ্যতামূলক নয়। যেমন, কোনো user তার phone number না-ও দিতে পারে।

```
type User = {
    id: number;
    name: string;
    email: string;
    phone?: string;
};

const user1: User = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com"
};

const user2: User = {
    id: 2,
    name: "Rahim",
    email: "rahim@example.com",
    phone: "01700000000"
};
```

`phone?: string` মানে `phone` property থাকতে পারে, আবার নাও থাকতে পারে।

কিন্তু property থাকলে সেটির value অবশ্যই string হতে হবে।

```
const user: User = {
    id: 3,
    name: "Karim",
    email: "karim@example.com",
    phone: 12345 // Error
};
```

### Optional property ব্যবহার করার সময় সতর্কতা

যেহেতু `phone` নাও থাকতে পারে, তাই এটি ব্যবহার করার আগে check করা ভালো।

```
function displayPhone(user: User): void {
    if (user.phone) {
        console.log(user.phone);
    } else {
        console.log("Phone number not provided");
    }
}
```

অথবা nullish coalescing operator ব্যবহার করতে পারো:

```
function getPhone(user: User): string {
    return user.phone ?? "No phone number";
}
```

এখানে `??` শুধু `null` বা `undefined` হলে fallback value ব্যবহার করে।

## 4. Readonly property — `readonly`

কখনো object তৈরি করার পরে কোনো property পরিবর্তন করা উচিত নয়। যেমন, user-এর ID তৈরি হয়ে গেলে সেটি accidentalভাবে পরিবর্তন করা থেকে আটকাতে চাইতে পারো।

```
type User = {
    readonly id: number;
    name: string;
    email: string;
};

const user: User = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com"
};

user.name = "Atiar Rahman"; // ঠিক
user.id = 2;                // TypeScript error
```

এখানে `readonly id` বোঝায়, TypeScript-এর type checking অনুযায়ী object তৈরির পরে `id` property-তে নতুন value assign করা যাবে না।

### `readonly` কি object-কে সম্পূর্ণ immutable করে?

না। এটি শুধু যে property-তে `readonly` দেওয়া হয়েছে, সেটিকে সরাসরি reassign করা আটকায়। এটি runtime protection নয় এবং nested object-কে নিজে থেকে immutable করে না।

```
type Profile = {
    readonly id: number;
    address: {
        city: string;
    };
};

const profile: Profile = {
    id: 1,
    address: {
        city: "Dhaka"
    }
};

profile.id = 2;                    // Error
profile.address.city = "Chattogram"; // ঠিক
```

এখানে `address` property readonly নয়, তাই এর ভেতরের `city` পরিবর্তন করা যায়।

আরেকটি বিষয় মনে রাখবে: `readonly` property-সহ object-কে সব পরিস্থিতিতে runtime-এ পরিবর্তন থেকে সুরক্ষিত করা যায় না। Runtime protection দরকার হলে আলাদা ব্যবস্থা নিতে হয়।

## 5. Nested object type

একটি object-এর মধ্যে আরেকটি object থাকলে তাকে nested object বলা হয়।

ধরা যাক, user-এর personal information এবং address আলাদা object হিসেবে রাখতে চাও।

```
type Address = {
    city: string;
    country: string;
    postalCode?: string;
};

type User = {
    id: number;
    name: string;
    address: Address;
};

const user: User = {
    id: 1,
    name: "Atiar",
    address: {
        city: "Dhaka",
        country: "Bangladesh",
        postalCode: "1207"
    }
};

console.log(user.address.city);
console.log(user.address.country);
```

এখানে `address: Address` দিয়ে বোঝানো হয়েছে, `address`-এর structure `Address` type অনুযায়ী হবে।

### Nested object-এর সুবিধা

ধরো, একটি ecommerce application-এ product-এর তথ্য এমন:

```
type Product = {
    id: number;
    name: string;
    price: number;
    category: {
        id: number;
        name: string;
    };
    inventory: {
        stock: number;
        isAvailable: boolean;
    };
};

const product: Product = {
    id: 101,
    name: "Mechanical Keyboard",
    price: 3500,
    category: {
        id: 5,
        name: "Accessories"
    },
    inventory: {
        stock: 20,
        isAvailable: true
    }
};

console.log(product.category.name);
console.log(product.inventory.stock);
```

এ ধরনের structure বাস্তব API response এবং React UI-তে খুব সাধারণ।

### Nested type আলাদা করে রাখা কেন ভালো?

একই `Address` একাধিক model-এ ব্যবহার করা গেলে পুনরায় একই structure লিখতে হবে না। তবে সব ক্ষেত্রে আলাদা type বানানোও জরুরি নয়—যে structure পুনর্ব্যবহার হবে বা যার আলাদা অর্থ আছে, সেটি আলাদা করা সুবিধাজনক।

## 6. Object-এর array

একাধিক user বা product-এর তালিকা তৈরি করতে object type-এর array ব্যবহার করা হয়।

```
type User = {
    id: number;
    name: string;
    email: string;
    isActive: boolean;
};

const users: User[] = [
    {
        id: 1,
        name: "Atiar",
        email: "atiar@example.com",
        isActive: true
    },
    {
        id: 2,
        name: "Rahim",
        email: "rahim@example.com",
        isActive: false
    }
];

const activeUsers = users.filter((user) => user.isActive);

activeUsers.forEach((user) => {
    console.log(user.name);
});
```

`User[]` মানে `User` type-এর object-গুলোর array।

একইভাবে `Array<User>`-ও লেখা যায়:

```
const users: Array<User> = [];
```

দুটিই বৈধ। সাধারণ array-এর ক্ষেত্রে `User[]` বেশি সংক্ষিপ্ত, আর generic type নিয়ে কাজ করার সময় `Array<User>` দেখতে পেতে পারো।

## 7. Excess property checking

এটি TypeScript-এর একটি গুরুত্বপূর্ণ বিষয়। Object literal-এ type-এ নির্ধারিত নয় এমন property দিলে TypeScript অনেক ক্ষেত্রে অতিরিক্ত property error দেখায়।

```
type User = {
    id: number;
    name: string;
};

const user: User = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com" // Error
};
```

কেন error? কারণ `User` type-এ `email` property নেই।

### তাহলে variable-এর মাধ্যমে দিলে কী হয়?

```
type User = {
    id: number;
    name: string;
};

const data = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com"
};

const user: User = data; // সাধারণত বৈধ
```

এখানে `data` variable-এ অতিরিক্ত `email` property থাকলেও assignment সাধারণত বৈধ হয়, কারণ `data`-তে `User`-এর প্রয়োজনীয় property-গুলো আছে।

TypeScript structural typing অনুসরণ করে: object-এ প্রয়োজনীয় structure থাকলে অনেক ক্ষেত্রে সেটি গ্রহণযোগ্য। কিন্তু সরাসরি object literal ব্যবহার করলে অতিরিক্ত property শনাক্ত করার জন্য excess property checking প্রয়োগ হয়।

গুরুত্বপূর্ণ: Excess property checking-কে অতিরিক্ত property নিষিদ্ধ করার সর্বজনীন নিয়ম মনে করবে না। Variable assignment, function argument এবং object literal-এর context অনুযায়ী আচরণ আলাদা হতে পারে।

### `satisfies` দিয়ে shape যাচাই

TypeScript-এ `satisfies` ব্যবহার করে object-এর structure যাচাই করা যায়, কিন্তু সাধারণত expression-এর inferred type অক্ষুণ্ণ থাকে।

```
type User = {
    id: number;
    name: string;
};

const user = {
    id: 1,
    name: "Atiar"
} satisfies User;

console.log(user.name);
```

যদি এখানে সরাসরি `email` যোগ করো, তাহলে এই object literal-এ excess property error পাবে।

`as User` দিয়ে type assertion করাও সম্ভব, কিন্তু সেটি ভুল structure-কে নিরাপদ প্রমাণ করে না। তাই শুধু error সরানোর জন্য `as` ব্যবহার করা ভালো অভ্যাস নয়।

## 8. `type` বনাম `interface`

TypeScript-এ object structure নির্ধারণ করার জন্য `type` এবং `interface`—দুটিই ব্যবহার করা যায়।

### একই object, দুইভাবে

`type` ব্যবহার করে:

```
type User = {
    id: number;
    name: string;
    email: string;
};

const user: User = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com"
};
```

`interface` ব্যবহার করে:

```
interface User {
    id: number;
    name: string;
    email: string;
}

const user: User = {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com"
};
```

এই দুই উদাহরণেই object-এর structure একই।

### প্রধান পার্থক্য

| বিষয়                        | `type`                              | `interface`                  |
| ---------------------------- | ----------------------------------- | ---------------------------- |
| Object structure             | হ্যাঁ                               | হ্যাঁ                        |
| Optional property            | হ্যাঁ                               | হ্যাঁ                        |
| Readonly property            | হ্যাঁ                               | হ্যাঁ                        |
| Union type তৈরি              | হ্যাঁ                               | সরাসরি নয়                   |
| Primitive alias              | হ্যাঁ                               | না                           |
| `extends` দিয়ে সম্প্রসারণ   | Intersection (`&`) ব্যবহার করা যায় | হ্যাঁ                        |
| একই নামে পুনরায় declaration | সাধারণত duplicate identifier error  | Declaration merging হতে পারে |

### `type` দিয়ে union তৈরি

`type` শুধু object-এর জন্য নয়।

```
type Status = "pending" | "success" | "failed";

let status: Status = "pending";

status = "success"; // ঠিক
status = "loading"; // Error
```

এখানে `Status` একটি union of string literals।

এ ধরনের type `type` alias দিয়ে সহজে তৈরি করা যায়।

### `interface` দিয়ে extend করা

ধরা যাক, `User`-এর structure-এর ওপর ভিত্তি করে `Admin` তৈরি করতে চাও।

```
interface User {
    id: number;
    name: string;
}

interface Admin extends User {
    role: "admin";
    permissions: string[];
}

const admin: Admin = {
    id: 1,
    name: "Atiar",
    role: "admin",
    permissions: ["read", "write", "delete"]
};
```

এখানে `Admin`-এর মধ্যে `User`-এর সব property আছে, পাশাপাশি `role` এবং `permissions` রয়েছে।

### `type` দিয়ে একই কাজ

```
type User = {
    id: number;
    name: string;
};

type Admin = User & {
    role: "admin";
    permissions: string[];
};

const admin: Admin = {
    id: 1,
    name: "Atiar",
    role: "admin",
    permissions: ["read", "write"]
};
```

`&`-কে intersection type বলা হয়। এখানে `Admin` type-এ `User` এবং অতিরিক্ত property-গুলো একসঙ্গে যুক্ত হয়েছে।

### Declaration merging

`interface` একই scope-এ একই নামে একাধিকবার declare করলে TypeScript তাদের property একত্র করতে পারে।

```
interface User {
    id: number;
}

interface User {
    name: string;
}

const user: User = {
    id: 1,
    name: "Atiar"
};
```

দুটি `interface User` একত্র হয়ে এমন structure তৈরি করেছে যাতে `id` ও `name` দুটিই দরকার।

অন্যদিকে, একই নামে দুটি `type User` ঘোষণা করলে duplicate identifier error হবে।

### তাহলে কোনটি ব্যবহার করবে?

সাধারণ নিয়ম হিসেবে:

- `type` ব্যবহার করো যখন union, intersection, primitive alias বা জটিল type composition দরকার।
- `interface` ব্যবহার করতে পারো যখন মূল উদ্দেশ্য object contract নির্ধারণ এবং `extends` দিয়ে সেটি সম্প্রসারণ করা।
- React component props-এর ক্ষেত্রে দুটিই প্রচলিত এবং বৈধ।

কোনোটিই সব ক্ষেত্রে অন্যটির চেয়ে ভালো নয়। Project-এ একটি consistent convention রাখা গুরুত্বপূর্ণ।

## 9. React component-এর props-এ Object type

এখন শিখি কীভাবে এই ধারণাগুলো React component-এ ব্যবহার করতে হয়।

ধরা যাক, তুমি একটি `UserCard` component বানাবে।

`UserCard.tsx`:

```
type User = {
    id: number;
    name: string;
    email: string;
    avatar?: string;
    readonly role: "user" | "admin";
};

type UserCardProps = {
    user: User;
    onViewProfile: (userId: number) => void;
};

function UserCard({ user, onViewProfile }: UserCardProps) {
    return (
        <article>
            <h2>{user.name}</h2>
            <p>{user.email}</p>
            <p>Role: {user.role}</p>

            {user.avatar && (
                <img
                    src={user.avatar}
                    alt={`${user.name}'s avatar`}
                    width={80}
                />
            )}

            <button onClick={() => onViewProfile(user.id)}>
                View Profile
            </button>
        </article>
    );
}

export default UserCard;
```

এখানে আমরা একসঙ্গে কয়েকটি বিষয় ব্যবহার করেছি:

- `User` হলো object type।
- `avatar?` একটি optional property।
- `readonly role` সরাসরি reassign করা যাবে না।
- `"user" | "admin"` হলো union type।
- `onViewProfile` একটি callback function prop।
- `UserCardProps` component-এর props-এর structure নির্ধারণ করেছে।

Parent component থেকে ব্যবহার:

```
import UserCard from "./UserCard";

function App() {
    const user = {
        id: 1,
        name: "Atiar",
        email: "atiar@example.com",
        role: "admin" as const
    };

    const handleViewProfile = (userId: number): void => {
        console.log("Profile ID:", userId);
    };

    return (
        <UserCard
            user={user}
            onViewProfile={handleViewProfile}
        />
    );
}

export default App;
```

এখানে `as const` ব্যবহার করে `role`-এর type-কে `"admin"` literal হিসেবে নির্দিষ্ট রাখা হয়েছে। বিকল্পভাবে, সরাসরি variable-টিকে `User` type দিতে পারো—সেক্ষেত্রে `"user" | "admin"` union-এর মধ্যেই value যাচাই হবে।

একটি বিষয় মনে রাখবে: TypeScript-এর object type API response-এর shape যাচাই করতে সাহায্য করে, কিন্তু runtime-এ API data স্বয়ংক্রিয়ভাবে validate করে না। বাইরের API থেকে data এলে প্রয়োজন অনুযায়ী runtime validation-ও করতে হবে।

## 10. Practical project — Product Catalog

এবার একটি ছোট product catalog তৈরি করো, যেখানে object type, nested object, optional property, readonly property এবং array একসঙ্গে ব্যবহার হবে।

`src/main.ts`:

```

type Category = {
    readonly id: number;
    name: string;
};

type Product = {
    readonly id: number;
    name: string;
    price: number;
    category: Category;
    stock: number;
    description?: string;
};

const products: Product[] = [
    {
        id: 101,
        name: "Keyboard",
        price: 1500,
        category: {
            id: 1,
            name: "Accessories"
        },
        stock: 10,
        description: "Mechanical keyboard"
    },
    {
        id: 102,
        name: "Mouse",
        price: 700,
        category: {
            id: 1,
            name: "Accessories"
        },
        stock: 0
    },
    {
        id: 103,
        name: "Monitor",
        price: 12000,
        category: {
            id: 2,
            name: "Displays"
        },
        stock: 5
    }
];

function getAvailableProducts(
    items: Product[]
): Product[] {
    return items.filter((product) => product.stock > 0);
}

function calculateTotalPrice(
    items: Product[]
): number {
    return items.reduce(
        (total, product) => total + product.price,
        0
    );
}

function displayProduct(product: Product): void {
    console.log(`Name: ${product.name}`);
    console.log(`Price: ${product.price}`);
    console.log(`Category: ${product.category.name}`);
    console.log(`Description: ${product.description ?? "Not provided"}`);
}

console.log("Available products:");
getAvailableProducts(products).forEach(displayProduct);

console.log("Total catalog price:", calculateTotalPrice(products));

```

চালাও:

```
npm run dev
```

এই project-এ `calculateTotalPrice()` সব product-এর price যোগ করছে, stock অনুযায়ী শুধু available product বের করছে এবং optional description না থাকলে fallback text দেখাচ্ছে।

Challenge: এখন `Product`-এ `discountPercent?: number` যোগ করো এবং discount প্রয়োগের পর প্রতিটি product-এর price বের করার function লেখো।

## 11. Practice checklist

### M01.09 Practice

0 / 6

Task 1 — User type

id, name, email এবং optional phone দিয়ে User type তৈরি করো।

Task 2 — Readonly

একটি Product type তৈরি করো, যেখানে id readonly হবে। এরপর id পরিবর্তন করার চেষ্টা করে TypeScript error দেখো।

Task 3 — Nested object

একটি Student type তৈরি করো, যার address-এর মধ্যে city ও country থাকবে।

Task 4 — Excess property checking

User type-এ নেই এমন property সরাসরি object literal-এ যোগ করো। তারপর object-টি variable-এ রেখে assign করে দুই আচরণ তুলনা করো।

Task 5 — Type বনাম interface

একই User structure প্রথমে type এবং পরে interface দিয়ে লেখো। এরপর Admin type/interface তৈরি করে অতিরিক্ত role property যোগ করো।

Task 6 — React props

একটি ProductCard component তৈরি করো, যাতে product object এবং onAddToCart callback prop হিসেবে গ্রহণ করবে।

## 12. Quiz — নিজেকে যাচাই করো

1\. \`phone?: string\` কী বোঝায়?

phone অবশ্যই দিতে হবে

phone ঐচ্ছিক

phone শুধু number হতে পারে

2\. \`readonly id: number\` কী করে?

Runtime-এ সম্পূর্ণ object freeze করে

TypeScript checking-এর সময় id reassign আটকায়

id-কে string বানায়

3\. Nested object-এর city কীভাবে access করবে?

user->city

user.address.city

user.city.address

4\. Excess property checking সাধারণত কখন দেখা যায়?

শুধু number যোগ করলে

Object literal-এ target type-এ নেই এমন property দিলে

প্রতিটি variable assignment-এ সব অতিরিক্ত property থাকলেই

5\. কোনটি union type তৈরি করতে পারে?

শুধু interface

শুধু class

type alias

6\. দুটি একই নামের interface declaration কী করতে পারে?

Declaration merging

সব property মুছে দিতে

স্বয়ংক্রিয়ভাবে class বানাতে

উত্তর যাচাই করো

## Lesson summary

এই লেসন শেষে তোমার বোঝা উচিত:

- `type` ও `interface` দিয়ে reusable object structure তৈরি করা।
- `?` দিয়ে optional property এবং `readonly` দিয়ে reassignment restriction নির্ধারণ করা।
- Nested object ও object array type করা।
- Excess property checking কীভাবে কাজ করে এবং কেন এটি সব অতিরিক্ত property-কে সর্বত্র নিষিদ্ধ করে না।
- React props-এ object ও callback type ব্যবহার করা।

পরবর্তী লেসন — M01.10: TypeScript Union, Intersection & Type Narrowing Deep Dive। সেখানে union (`|`), intersection (`&`), discriminated union, type guards, `in`, `instanceof` এবং exhaustive checking শিখব।

----
# M01.10 — TypeScript Union, Intersection & Type Narrowing Deep Dive

এই লেসনে আমরা শিখব কীভাবে TypeScript-এ একাধিক সম্ভাব্য type নিয়ে কাজ করতে হয় এবং কীভাবে TypeScript-কে বোঝাতে হয় যে নির্দিষ্ট মুহূর্তে কোনো value আসলে কোন type-এর।

React ও Next.js-এ API response, login status, loading state, error handling এবং role-based UI তৈরিতে এই বিষয়গুলো খুবই গুরুত্বপূর্ণ।

## এই লেসনে যা শিখবে

#### 01

Union types — \`|\`

#### 02

Intersection types — \`&\`

#### 03

Type narrowing এবং \`typeof\`

#### 04

\`in\` ও \`instanceof\` type guards

#### 05

Custom type guard

#### 06

Discriminated unions

#### 07

\`never\` ও exhaustive checking

#### 08

React-এর বাস্তব উদাহরণ

## 1. Union type — `|`

Union type মানে একটি value একাধিক নির্দিষ্ট type-এর যেকোনো একটি হতে পারে।

ধরা যাক, একটি function কখনো number, কখনো string গ্রহণ করবে।

```
function printId(id: number | string): void {
    console.log(id);
}

printId(101);       // ঠিক
printId("USER-101"); // ঠিক

// printId(true);   // Error
```

এখানে:

```
number | string
```

মানে `number` অথবা `string`।

### Union type-এর বাস্তব ব্যবহার

ধরা যাক, কোনো API থেকে product ID number বা string—দুই ধরনেরই আসতে পারে।

```
type ProductId = number | string;

const productId1: ProductId = 101;
const productId2: ProductId = "PROD-101";
```

একইভাবে, কোনো operation-এর status নির্দিষ্ট কয়েকটি মানের মধ্যে সীমাবদ্ধ রাখতে পারো।

```
type Status = "pending" | "success" | "failed";

let status: Status = "pending";

status = "success"; // ঠিক
status = "loading"; // Error
```

এটিকে string literal union বলা হয়। এখানে `Status`-এ যেকোনো string নয়, শুধু নির্ধারিত তিনটি string গ্রহণযোগ্য।

React-এ যেমন:

```
type ButtonProps = {
    variant: "primary" | "secondary" | "danger";
    label: string;
};

function Button({ variant, label }: ButtonProps) {
    return <button className={variant}>{label}</button>;
}
```

এখন `variant="danger"` দেওয়া যাবে, কিন্তু `variant="green"` দিলে TypeScript error দেখাবে।

## 2. Union type-এর সমস্যা: সব operation সব type-এ চলে না

নিচের উদাহরণটি দেখো:

```
function printValue(value: string | number): void {
    console.log(value.toUpperCase()); // Error
}
```

কেন error?

কারণ `toUpperCase()` string-এর method, কিন্তু `value` number-ও হতে পারে। TypeScript নিশ্চিত নয় যে এখানে string আছে।

এই সমস্যার সমাধান হলো type narrowing।

```
function printValue(value: string | number): void {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}

printValue("typescript"); // TYPESCRIPT
printValue(25.5);         // 25.50
```

`typeof value === "string"` condition-এর ভেতরে TypeScript জানে `value` string। `else` branch-এ এই উদাহরণের union থেকে `value` number।

এভাবেই TypeScript-এর কাছে সম্ভাব্য type-গুলোকে ধাপে ধাপে সংকুচিত করাকে type narrowing বলে।

## 3. Intersection type — `&`

Intersection type একাধিক type-এর requirement একত্র করে। কোনো value-কে সবগুলো type-এর শর্ত পূরণ করতে হয়।

ধরা যাক, user-এর basic information এবং তার permission আলাদা করে define করা হয়েছে।

```
type User = {
    id: number;
    name: string;
};

type Permissions = {
    canRead: boolean;
    canWrite: boolean;
};

type Admin = User & Permissions;

const admin: Admin = {
    id: 1,
    name: "Atiar",
    canRead: true,
    canWrite: true
};
```

এখানে:

```
type Admin = User & Permissions;
```

মানে `Admin`-এর মধ্যে `User` এবং `Permissions`—দুই type-এর সব property থাকতে হবে।

### Union বনাম Intersection

## `A | B`

Union

A অথবা B হতে পারে। কোন operation করা যাবে, তা নির্ভর করে কোন property বা method দুই ধরনের value-তেই নিরাপদে পাওয়া যায় এবং narrowing হয়েছে কি না।

## `A & B`

Intersection

A এবং B—দুই type-এর requirement একসঙ্গে পূরণ করতে হবে।

### Intersection-এর আরেকটি উদাহরণ

```
type HasName = {
    name: string;
};

type HasAge = {
    age: number;
};

type Person = HasName & HasAge;

const person: Person = {
    name: "Atiar",
    age: 25
};
```

`Person`-এ `name` এবং `age` দুটোই দরকার।

সতর্কতা: Intersection সব সময় সুন্দরভাবে merge হবে এমন নয়। একই property-এর type পরস্পর অসামঞ্জস্যপূর্ণ হলে resulting type ব্যবহার করা অসম্ভবও হতে পারে।

```
type A = {
    id: string;
};

type B = {
    id: number;
};

type Combined = A & B;
```

এখানে `Combined["id"]`-এর জন্য একই value-কে একই সঙ্গে `string` এবং `number` হতে হবে। তাই `id` কার্যত `never`-এর মতো অসম্ভব type হয়ে যায়।

## 4. Type narrowing — `typeof`

Union type শেখার পরে সবচেয়ে দরকারি বিষয় হলো narrowing।

TypeScript-এ প্রচলিত `typeof` check:

| Condition                  | TypeScript কী বুঝতে পারে |
| -------------------------- | ------------------------ |
| `typeof x === "string"`    | `string`                 |
| `typeof x === "number"`    | `number`                 |
| `typeof x === "boolean"`   | `boolean`                |
| `typeof x === "undefined"` | `undefined`              |
| `typeof x === "function"`  | Function type            |
| `x === null`               | `null`                   |

একটি উদাহরণ:

```
function formatValue(value: string | number | boolean): string {
    if (typeof value === "string") {
        return value.trim();
    }

    if (typeof value === "number") {
        return value.toFixed(2);
    }

    return value ? "Yes" : "No";
}

console.log(formatValue("  Hello  ")); // Hello
console.log(formatValue(12.5));        // 12.50
console.log(formatValue(true));        // Yes
```

প্রতিটি branch-এ `value`-এর type আরও নির্দিষ্ট হয়েছে।

### `null` check

```
function getLength(value: string | null): number {
    if (value === null) {
        return 0;
    }

    return value.length;
}
```

এখানে `null` branch থেকে বের হওয়ার পরে TypeScript জানে `value` একটি string।

## 5. `in` operator দিয়ে type guard

কখনো দুই ধরনের object-এর property আলাদা থাকে। তখন `in` operator দিয়ে বোঝা যায় object-এ নির্দিষ্ট property আছে কি না।

```
type EmailUser = {
    name: string;
    email: string;
};

type PhoneUser = {
    name: string;
    phone: string;
};

function contactUser(user: EmailUser | PhoneUser): string {
    if ("email" in user) {
        return `Email: ${user.email}`;
    }

    return `Phone: ${user.phone}`;
}

console.log(
    contactUser({ name: "Rahim", email: "rahim@example.com" })
);

console.log(
    contactUser({ name: "Karim", phone: "01700000000" })
);
```

এখানে:

```
"email" in user
```

TypeScript-কে বলে, এই branch-এ `user`-এর `email` property আছে। ফলে `EmailUser` হিসেবে কাজ করা যায়।

মনে রাখবে, `in` property-এর অস্তিত্ব যাচাই করে। এটি নিজে থেকে property-এর value-এর runtime type যাচাই করে না; আর দুই type-এই একই property থাকলে narrowing সীমিত হতে পারে।

## 6. `instanceof` দিয়ে type guard

`instanceof` ব্যবহার করা হয় কোনো object নির্দিষ্ট class বা constructor-এর instance কি না যাচাই করতে।

```
class Dog {
    bark(): string {
        return "Woof!";
    }
}

class Cat {
    meow(): string {
        return "Meow!";
    }
}

function makeSound(animal: Dog | Cat): string {
    if (animal instanceof Dog) {
        return animal.bark();
    }

    return animal.meow();
}

console.log(makeSound(new Dog())); // Woof!
console.log(makeSound(new Cat())); // Meow!
```

এখানে:

```
animal instanceof Dog
```

সত্য হলে TypeScript `animal`-কে `Dog` হিসেবে narrow করতে পারে।

### `typeof`, `in`, `instanceof` — কখন কোনটি?

- `typeof`: string, number, boolean-এর মতো primitive type check করতে।
- `in`: object-এর মধ্যে কোনো property আছে কি না check করতে।
- `instanceof`: class বা constructor-এর instance check করতে।

সাধারণ plain object-এর shape যাচাই করতে `in` বা custom type guard বেশি উপযোগী হতে পারে। `instanceof` মূলত runtime prototype chain-এর ওপর নির্ভর করে, তাই JSON থেকে পাওয়া plain object-কে class instance হিসেবে যাচাই করার জন্য এটি সাধারণত উপযুক্ত নয়।

## 7. Custom type guard

কখনো built-in guard যথেষ্ট নয়। তখন নিজের type guard function তৈরি করতে পারো।

TypeScript-এ বিশেষ syntax আছে:

```
value is User
```

এটি একটি type predicate।

```
type User = {
    id: number;
    name: string;
};

function isUser(value: unknown): value is User {
    if (typeof value !== "object" || value === null) {
        return false;
    }

    if (!("id" in value) || !("name" in value)) {
        return false;
    }

    return (
        typeof value.id === "number" &&
        typeof value.name === "string"
    );
}

const data: unknown = {
    id: 1,
    name: "Atiar"
};

if (isUser(data)) {
    console.log(data.name); // Atiar
}
```

ধাপে ধাপে বুঝি:

1. `unknown` মানে data-এর type আগে থেকে নিশ্চিত নয়।
2. প্রথমে যাচাই করা হয়েছে যে value `null` নয় এবং object।
3. এরপর `id` ও `name` property আছে কি না দেখা হয়েছে।
4. শেষে property দুটির value-এর type যাচাই করা হয়েছে।
5. সব check পাস করলে `isUser()` সত্য return করে, আর TypeScript `data`-কে `User` হিসেবে ব্যবহার করতে দেয়।

বাস্তব ক্ষেত্রে: API response, local storage বা JSON থেকে আসা data ব্যবহার করার আগে এমন validation দরকার হতে পারে। Type assertion যেমন `data as User` শুধু TypeScript-কে বলে data-কে `User` হিসেবে বিবেচনা করতে; এটি runtime-এ data যাচাই করে না।

এই উদাহরণটি একটি সাধারণ `User` object-এর প্রয়োজনীয় property যাচাই করে। আরও জটিল data হলে nested property, array এবং অতিরিক্ত validation যোগ করতে হবে।

## 8. Discriminated union — খুব গুরুত্বপূর্ণ

এটি TypeScript-এর সবচেয়ে কার্যকর pattern-গুলোর একটি, বিশেষ করে React UI, API state এবং business logic-এ।

ধরা যাক, একটি API call-এর তিনটি অবস্থা থাকতে পারে:

- Loading
- Success
- Error

সাধারণভাবে লিখলে:

```
type ApiState = {
    status: "loading" | "success" | "error";
    data?: string;
    error?: string;
};
```

কিন্তু এই design-এ এমন object-ও তৈরি করা সম্ভব যেখানে `status: "success"` অথচ `data` নেই, অথবা `status: "loading"` অথচ অপ্রয়োজনীয় `error` আছে।

আরও ভালো design হলো discriminated union।

```
type LoadingState = {
    status: "loading";
};

type SuccessState = {
    status: "success";
    data: string;
};

type ErrorState = {
    status: "error";
    error: string;
};

type ApiState = LoadingState | SuccessState | ErrorState;
```

এখানে `status` হলো discriminant বা নির্ধারক property।

প্রতিটি variant-এর `status`-এর মান আলাদা। তাই TypeScript সেই মান দেখে object-এর সঠিক shape বুঝতে পারে।

```
function renderState(state: ApiState): string {
    switch (state.status) {
        case "loading":
            return "Loading...";

        case "success":
            return `Data: ${state.data}`;

        case "error":
            return `Error: ${state.error}`;
    }
}
```

এখন `status === "success"` হলে TypeScript জানে `data` আছে। `status === "error"` হলে জানে `error` আছে।

নিচের object-গুলো বৈধ:

```
const loading: ApiState = {
    status: "loading"
};

const success: ApiState = {
    status: "success",
    data: "User loaded"
};

const failed: ApiState = {
    status: "error",
    error: "Network error"
};
```

কিন্তু এই object-টি error দেবে:

```
const invalid: ApiState = {
    status: "success",
    // data নেই
};
```

কারণ success state-এ `data` বাধ্যতামূলক।

### React-এ Discriminated union

ধরা যাক, তোমার একটি component API-এর result দেখাবে।

```
type ApiState =
    | { status: "loading" }
    | { status: "success"; data: string }
    | { status: "error"; error: string };

type ResultProps = {
    state: ApiState;
};

function Result({ state }: ResultProps) {
    if (state.status === "loading") {
        return <p>Loading...</p>;
    }

    if (state.status === "error") {
        return <p>Error: {state.error}</p>;
    }

    return <p>Result: {state.data}</p>;
}

export default Result;
```

এই pattern ব্যবহার করলে state-এর সঙ্গে সম্পর্কিত data সঠিকভাবে type করা যায়। ফলে `loading`, `success` এবং `error`-এর জন্য আলাদা আলাদা ভুল combination তৈরি হওয়ার সম্ভাবনা কমে।

## 9. Exhaustive checking এবং `never`

ধরা যাক, তোমার union type-এ তিনটি status আছে। পরে তুমি নতুন একটি status যোগ করলে, কিন্তু `switch` statement-এ সেটি handle করতে ভুলে গেলে—কীভাবে TypeScript-এর সাহায্যে সেই ভুল ধরবে?

এখানে `never` কাজে আসে।

```
type Status = "pending" | "success" | "failed";

function assertNever(value: never): never {
    throw new Error(`Unexpected value: ${value}`);
}

function getStatusMessage(status: Status): string {
    switch (status) {
        case "pending":
            return "Please wait";

        case "success":
            return "Completed";

        case "failed":
            return "Something went wrong";

        default:
            return assertNever(status);
    }
}
```

এখন `Status`-এ নতুন variant যোগ করি:

```
type Status = "pending" | "success" | "failed" | "cancelled";
```

কিন্তু `getStatusMessage()`-এ `cancelled` handle করা হয়নি।

তখন `assertNever(status)`-এ TypeScript error দেখাবে, কারণ `default` branch-এ `status` আর `never` নয়—এটি `"cancelled"` হতে পারে।

এটাই exhaustive checking: সব সম্ভাব্য variant handle করা হয়েছে কি না, তা compile time-এ নিশ্চিত করা।

### `never` কেন আসে?

`never` বোঝায় এমন type যার কোনো সম্ভাব্য value নেই।

যখন একটি union-এর সব variant handle করা হয়ে যায়, তখন অবশিষ্ট branch-এ আর কোনো সম্ভাব্য value থাকে না। সেই অবস্থায় TypeScript type-টিকে `never` হিসেবে narrow করতে পারে।

Exhaustive checking বিশেষভাবে উপকারী:

- API state handling
- User role বা permission
- Payment status
- Order status
- React component-এর discriminated props

## 10. বাস্তব project example — Order Status

এবার ecommerce project-এর একটি উদাহরণ দেখি।

```
type OrderStatus =
    | { status: "pending"; createdAt: string }
    | { status: "paid"; transactionId: string }
    | { status: "shipped"; trackingNumber: string }
    | { status: "cancelled"; reason: string };

function describeOrder(order: OrderStatus): string {
    switch (order.status) {
        case "pending":
            return `Created at ${order.createdAt}`;

        case "paid":
            return `Transaction: ${order.transactionId}`;

        case "shipped":
            return `Tracking: ${order.trackingNumber}`;

        case "cancelled":
            return `Reason: ${order.reason}`;

        default:
            return assertNever(order);
    }
}

function assertNever(value: never): never {
    throw new Error(`Unhandled order: ${JSON.stringify(value)}`);
}

const order: OrderStatus = {
    status: "shipped",
    trackingNumber: "BD-12345"
};

console.log(describeOrder(order));
```

প্রতিটি status-এর জন্য আলাদা প্রয়োজনীয় property আছে। ফলে `shipped` order-এ `trackingNumber` বাদ দিলে TypeScript error হবে।

এখানে TypeScript compile time-এ object-এর structure যাচাই করে। কিন্তু database বা API থেকে আসা order-এর status ও data runtime-এ যাচাই করার দায়িত্বও তোমাকে নিতে হবে।

## 11. Practice tasks — নিজে code লেখো

### M01.10 Practice checklist

0 / 8

Task 1 — Union type

একটি ProductId তৈরি করো, যা number অথবা string হতে পারবে।

Task 2 — Type narrowing

একটি function লেখো যা string পেলে uppercase এবং number পেলে fixed decimal format return করবে।

Task 3 — Intersection

Person ও Employee type তৈরি করে Employee = Person & EmployeeDetails-এর মতো intersection বানাও।

Task 4 — in operator

EmailContact ও PhoneContact type তৈরি করে in operator দিয়ে contact method নির্ধারণ করো।

Task 5 — Custom guard

unknown value থেকে User object-এর id ও name যাচাই করার isUser function লেখো।

Task 6 — Discriminated union

PaymentState তৈরি করো: pending, paid ও failed। প্রতিটি state-এর জন্য উপযুক্ত data নির্ধারণ করো।

Task 7 — Exhaustive checking

PaymentState-এর সব variant switch দিয়ে handle করো এবং assertNever ব্যবহার করো।

Task 8 — React UI

Loading, success ও error state অনুযায়ী আলাদা UI দেখায় এমন component তৈরি করো।

## 12. Quiz — নিজের জ্ঞান যাচাই করো

1\. \`string | number\` কী বোঝায়?

string এবং number দুটোই একসঙ্গে

string অথবা number

শুধু string

2\. \`User & Permissions\` কী বোঝায়?

User অথবা Permissions

দুই type-এর requirement একসঙ্গে

দুটি type মুছে যায়

3\. \`typeof value === 'string'\` কী কাজে লাগে?

Type narrowing

Object freeze

API request

4\. \`'email' in user\` কী যাচাই করে?

Email পাঠায়

Object-এ email property আছে কি না

Email অবশ্যই valid কি না

5\. \`instanceof\` সাধারণত কী যাচাই করে?

Constructor বা class-এর instance কি না

শুধু string কি না

Object-এর সব property সঠিক কি না

6\. Discriminated union-এ \`status\` property-এর ভূমিকা কী?

সব type-কে string বানায়

কোন variant সক্রিয় তা নির্ধারণে সাহায্য করে

সব property optional করে

7\. Exhaustive checking-এ \`never\` কেন ব্যবহার হয়?

সব branch skip করতে

সব সম্ভাব্য variant handle হয়েছে কি না ধরতে

Runtime validation বাদ দিতে

উত্তর যাচাই করো

## Lesson summary

আজকের সবচেয়ে গুরুত্বপূর্ণ বিষয়গুলো:

- `|` = union; value একাধিক type-এর যেকোনো একটি হতে পারে।
- `&` = intersection; সব type-এর requirement একসঙ্গে পূরণ করতে হবে।
- Type narrowing-এর মাধ্যমে `typeof`, `in`, `instanceof` এবং custom guard ব্যবহার করে type নির্দিষ্ট করা যায়।
- Discriminated union দিয়ে প্রতিটি state-এর জন্য আলাদা ও নিরাপদ object structure তৈরি করা যায়।
- `never` এবং exhaustive checking দিয়ে নতুন variant handle করতে ভুলে গেলে TypeScript-এর সাহায্যে error ধরা যায়।

পরবর্তী লেসন — M01.11: TypeScript Arrays, Tuples & Collections Deep Dive। সেখানে typed arrays, readonly arrays, tuples, rest tuples, array methods, `Map`, `Set` এবং collection-এর type নিয়ে আরও গভীরভাবে শিখব।

----
# M01.11 — TypeScript Arrays, Tuples & Collections Deep Dive

এই লেসনে আমরা শিখব কীভাবে TypeScript-এ একাধিক data store করতে হয় এবং সেই data type-safe উপায়ে ব্যবহার করতে হয়। React-এর list rendering, API থেকে আসা product list, user permissions, unique IDs এবং key-value data নিয়ে কাজ করার সময় এগুলো খুব কাজে লাগবে।

## এই লেসনে যা শিখবে

#### 01

Typed arrays — \`number[]\`, \`string[]\`, \`Array\<T>\`

#### 02

Mixed-type arrays ও union types

#### 03

Readonly arrays

#### 04

Tuples ও optional tuple elements

#### 05

Rest tuples ও named tuple elements

#### 06

Array methods — map, filter, find, reduce

#### 07

Map — key-value collection

#### 08

Set — unique values

#### 09

React-এ typed collections

#### 10

Practice project ও quiz

## 1. Typed arrays

Array হলো একাধিক value রাখার collection। TypeScript-এ array-এর element-এর type নির্দিষ্ট করা যায়।

```
const numbers: number[] = [10, 20, 30, 40];
const names: string[] = ["Atiar", "Rahim", "Karim"];
const activeUsers: boolean[] = [true, false, true];
```

এখন TypeScript নিশ্চিত করবে যে `numbers`-এ number এবং `names`-এ string থাকবে।

```
const numbers: number[] = [10, 20, 30];

numbers.push(40);     // ঠিক
numbers.push("50");   // TypeScript error
```

### `Array<T>` syntax

একই array type আরেকভাবে লেখা যায়:

```
const prices: Array<number> = [100, 200, 300];
const products: Array<string> = ["Keyboard", "Mouse"];
```

এখানে `T` হলো generic type-এর placeholder। পরে generic নিয়ে আরও বিস্তারিত শিখব।

| Syntax          | অর্থ                 |
| --------------- | -------------------- |
| `number[]`      | Number array         |
| `string[]`      | String array         |
| `boolean[]`     | Boolean array        |
| `Array<number>` | Number array         |
| `Array<User>`   | User object-এর array |

সাধারণ array-এর ক্ষেত্রে `number[]` এবং `Array<number>` দুটোই ঠিক।

## 2. Mixed-type arrays ও union

একটি array-তে একাধিক type-এর value রাখতে চাইলে union type ব্যবহার করা যায়।

```
const values: (string | number)[] = [
    "Atiar",
    25,
    "Dhaka",
    100
];

values.push("Bangladesh"); // ঠিক
values.push(200);          // ঠিক
values.push(true);         // Error
```

`(string | number)[]` মানে array-এর প্রতিটি element string অথবা number হতে পারে।

একটি সাধারণ ভুল:

```
const values: string | number[] = [10, 20, 30];
```

এখানে type-টির অর্থ `string` অথবা `number[]`—এটি string ও number-এর mixed array নয়।

Mixed array চাইলে লিখবে:

```
const values: (string | number)[] = ["Hello", 10, "World"];
```

### Object-এর array

বাস্তব project-এ object array খুবই গুরুত্বপূর্ণ।

```
type Product = {
    id: number;
    name: string;
    price: number;
};

const products: Product[] = [
    { id: 1, name: "Keyboard", price: 1500 },
    { id: 2, name: "Mouse", price: 700 },
    { id: 3, name: "Monitor", price: 12000 }
];
```

এখন `products`-এর প্রতিটি element-এ `id`, `name` এবং `price` থাকতে হবে।

## 3. Readonly arrays

কখনো এমন array দরকার হয় যার element পরিবর্তন করা যাবে না—অন্তত TypeScript-এর type checking অনুযায়ী।

```
const numbers: readonly number[] = [10, 20, 30];

console.log(numbers[0]); // 10

// numbers.push(40); // Error
// numbers[0] = 100; // Error
```

আরেকটি syntax:

```
const names: ReadonlyArray<string> = ["Atiar", "Rahim"];
```

দুটিই readonly string বা number array বোঝাতে পারে।

### Readonly array function-এ ব্যবহার

```
function calculateTotal(prices: readonly number[]): number {
    return prices.reduce((total, price) => total + price, 0);
}

const prices = [100, 200, 300];

console.log(calculateTotal(prices)); // 600
```

এখানে function array-এর value পড়তে পারবে, কিন্তু array পরিবর্তন করতে পারবে না।

```
function showPrices(prices: readonly number[]): void {
    console.log(prices);

    // prices.push(400); // Error
}
```

কেন এটি উপকারী?

- Function-এর ভেতরে ভুল করে array পরিবর্তন করা ঠেকাতে।
- Immutable programming style অনুসরণ করতে।
- React state-এর সঙ্গে কাজ করার সময় mutation এড়াতে সাহায্য করতে।

তবে `readonly` runtime-এ array freeze করে না। এটি TypeScript-এর compile-time restriction।

### `readonly` বনাম `const`

```
const names = ["Atiar", "Rahim"];

names.push("Karim"); // ঠিক
// names = [];       // Error
```

`const` variable-টিকে অন্য array দিয়ে reassign করতে বাধা দেয়। কিন্তু array-এর element পরিবর্তন করতে বাধা দেয় না।

অন্যদিকে:

```
const names: readonly string[] = ["Atiar", "Rahim"];

// names.push("Karim"); // Error
```

এখানে array-এর element পরিবর্তনের অনুমতি নেই।

## 4. Tuples — নির্দিষ্ট অবস্থানে নির্দিষ্ট type

সাধারণ array-তে একই ধরনের অনেক value রাখা যায়। কিন্তু কোনো collection-এ প্রতিটি অবস্থানের type নির্দিষ্ট করতে চাইলে tuple ব্যবহার করা যায়।

```
const user: [number, string] = [1, "Atiar"];
```

এখানে:

- প্রথম element `number`
- দ্বিতীয় element `string`

ভুল করলে error হবে:

```
const user: [number, string] = ["Atiar", 1]; // Error
```

### Tuple কেন দরকার?

ধরা যাক, কোনো function-এর ফলাফল হিসেবে coordinate ফেরত দেবে:

```
type Coordinate = [number, number];

const point: Coordinate = [23.8103, 90.4125];

const latitude = point[0];
const longitude = point[1];
```

এখানে tuple-এর প্রথম ও দ্বিতীয় অবস্থান নির্দিষ্ট অর্থ বহন করে।

### Named tuple elements

Tuple-এর প্রতিটি position-এর নাম দিলে কোড পড়তে সুবিধা হয়।

```
type Coordinate = [latitude: number, longitude: number];

const point: Coordinate = [23.8103, 90.4125];

console.log(point[0]); // latitude
console.log(point[1]); // longitude
```

এখানে `latitude` ও `longitude` নাম দুটি readability বাড়ায়; runtime-এ এগুলো আলাদা property তৈরি করে না।

### Optional tuple element

Tuple-এর কোনো element ঐচ্ছিক হতে পারে।

```
type UserRecord = [id: number, name: string, age?: number];

const user1: UserRecord = [1, "Atiar"];
const user2: UserRecord = [2, "Rahim", 25];
```

এখানে `age` না দিলেও tuple বৈধ।

### Readonly tuple

```
const point: readonly [number, number] = [10, 20];

// point[0] = 50; // Error
// point.push(30); // Error
```

Readonly tuple-এ position-এর value reassign করা বা array-এর element পরিবর্তনকারী method ব্যবহার করা যায় না।

## 5. Rest tuples

Rest tuple ব্যবহার করে function-এর fixed parameter-এর পরে নির্দিষ্ট ধরনের অতিরিক্ত parameter গ্রহণ করা যায়।

```
type LogArguments = [message: string, ...values: number[]];

const args: LogArguments = ["Scores", 10, 20, 30];
```

এখানে প্রথম element string, এরপর শূন্য বা একাধিক number থাকতে পারে।

Function-এ ব্যবহার:

```
function logScores(message: string, ...scores: number[]): void {
    console.log(message);
    console.log(scores);
}

logScores("Scores", 10, 20, 30);
```

এখানে `...scores` হলো rest parameter, আর `number[]` হলো তার type।

Tuple দিয়ে function parameter list-ও model করা যায়:

```
type SearchArguments = [query: string, page?: number];

function search(...args: SearchArguments): void {
    const [query, page = 1] = args;
    console.log(`Searching "${query}" on page ${page}`);
}

search("TypeScript");
search("React", 2);
```

এটি উপকারী যখন একটি function-এর parameter list-কে reusable type হিসেবে সংজ্ঞায়িত করতে হয়।

## 6. Array methods — `map`, `filter`, `find`, `reduce`

Array type জানা থাকলে TypeScript অনেক method-এর callback parameter-এর type নিজে infer করতে পারে।

### `map()` — প্রতিটি element রূপান্তর করা

```
const prices: number[] = [100, 200, 300];

const doubledPrices = prices.map((price) => price * 2);

console.log(doubledPrices); // [200, 400, 600]
```

`map()` নতুন array return করে। এখানে `price`-এর type `number`, কারণ মূল array `number[]`।

Object array-এর ক্ষেত্রে:

```
type Product = {
    id: number;
    name: string;
    price: number;
};

const products: Product[] = [
    { id: 1, name: "Keyboard", price: 1500 },
    { id: 2, name: "Mouse", price: 700 }
];

const productNames = products.map((product) => product.name);

console.log(productNames); // ["Keyboard", "Mouse"]
```

এখানে output-এর type `string[]`।

### `filter()` — শর্ত পূরণ করা element রাখা

```
const prices = [100, 250, 500, 1000];

const expensivePrices = prices.filter((price) => price >= 500);

console.log(expensivePrices); // [500, 1000]
```

`filter()` এমন নতুন array তৈরি করে যাতে শুধু শর্ত পূরণ করা element থাকে।

Object array:

```
const products: Product[] = [
    { id: 1, name: "Keyboard", price: 1500 },
    { id: 2, name: "Mouse", price: 700 },
    { id: 3, name: "Monitor", price: 12000 }
];

const expensiveProducts = products.filter((product) => product.price > 1000);
```

### `find()` — প্রথম matching element

```
const product = products.find((item) => item.id === 2);

console.log(product);
```

এখানে একটি গুরুত্বপূর্ণ বিষয়: `find()` কোনো matching element না পেলে `undefined` return করে।

তাই TypeScript সাধারণত `Product | undefined` type infer করবে।

```
const product = products.find((item) => item.id === 10);

if (product) {
    console.log(product.name);
} else {
    console.log("Product not found");
}
```

এই check-টি type narrowing-এরও একটি উদাহরণ।

### `reduce()` — একটি ফলাফল তৈরি করা

```
const prices = [100, 200, 300];

const total = prices.reduce((sum, price) => sum + price, 0);

console.log(total); // 600
```

এখানে `sum` হলো চলমান total, `price` হলো বর্তমান element এবং `0` হলো initial value।

Ecommerce উদাহরণ:

```
const totalPrice = products.reduce(
    (total, product) => total + product.price,
    0
);
```

এখানে সব product-এর price যোগ হচ্ছে।

### Array methods-এর তুলনা

| Method     | কাজ                                 | Return                   |
| ---------- | ----------------------------------- | ------------------------ |
| `map()`    | প্রতিটি element রূপান্তর করে        | নতুন array               |
| `filter()` | শর্ত পূরণ করা element রাখে          | নতুন array               |
| `find()`   | প্রথম matching element খোঁজে        | Element অথবা `undefined` |
| `reduce()` | সব element থেকে একটি ফলাফল তৈরি করে | Accumulator-এর type      |

## 7. `Map<K, V>` — Key-value collection

`Map` হলো এমন একটি collection, যেখানে key-এর সঙ্গে value সংরক্ষণ করা হয়। JavaScript object-এর মতো মনে হলেও `Map`-এর key যেকোনো type-এর হতে পারে এবং এতে `set()`, `get()`, `has()` ও `delete()`-এর মতো method আছে।

TypeScript-এ:

```
const users = new Map<number, string>();

users.set(1, "Atiar");
users.set(2, "Rahim");

console.log(users.get(1)); // Atiar
console.log(users.get(3)); // undefined
console.log(users.has(2)); // true
```

এখানে:

- `Map<number, string>` — key হবে number, value হবে string।
- `set(key, value)` — entry যোগ বা update করে।
- `get(key)` — value দেয়; key না থাকলে `undefined`।
- `has(key)` — key আছে কি না জানায়।
- `delete(key)` — entry মুছে দেয়।

### বাস্তব উদাহরণ — Product lookup

```
type Product = {
    id: number;
    name: string;
    price: number;
};

const productMap = new Map<number, Product>();

productMap.set(101, {
    id: 101,
    name: "Keyboard",
    price: 1500
});

productMap.set(102, {
    id: 102,
    name: "Mouse",
    price: 700
});

const product = productMap.get(101);

if (product) {
    console.log(product.name);
    console.log(product.price);
}
```

এখানে product ID দিয়ে product খুঁজে পাওয়া যায়।

### `Map` এবং সাধারণ object-এর পার্থক্য

| বিষয়          | `Map`                        | সাধারণ object                      |
| -------------- | ---------------------------- | ---------------------------------- |
| Key            | যেকোনো type                  | String বা symbol                   |
| Entry count    | `size` property              | সাধারণত `Object.keys()` দিয়ে গণনা |
| Iteration      | সরাসরি iterable              | সাধারণত `Object.entries()`         |
| Entry যোগ/মোছা | `set()` / `delete()`         | Property assignment / `delete`     |
| ব্যবহার        | Dynamic key-value collection | Named properties ও structured data |

একটি সাধারণ object-ও অনেক ক্ষেত্রে ভালো পছন্দ। `Map` বিশেষভাবে উপকারী যখন dynamic key-value collection নিয়ে কাজ করছ।

### Map iterate করা

```
const scores = new Map<string, number>();

scores.set("Atiar", 90);
scores.set("Rahim", 85);

for (const [name, score] of scores) {
    console.log(`${name}: ${score}`);
}
```

আউটপুট:

```
Atiar: 90
Rahim: 85
```

`Map` insertion order বজায় রাখে, তাই iteration সাধারণত entry যোগ করার ক্রম অনুসরণ করে।

## 8. `Set<T>` — Unique values

`Set` এমন একটি collection, যেখানে একই value একাধিকবার রাখা যায় না।

```
const ids = new Set<number>();

ids.add(101);
ids.add(102);
ids.add(101);

console.log(ids.size); // 2
console.log(ids.has(101)); // true
```

এখানে `101` দ্বিতীয়বার যোগ করার পরও `Set`-এ একবারই আছে।

### Array থেকে duplicate বাদ দেওয়া

```
const numbers = [1, 2, 2, 3, 3, 4, 4];

const uniqueNumbers = [...new Set(numbers)];

console.log(uniqueNumbers); // [1, 2, 3, 4]
```

ব্যাখ্যা:

1. `new Set(numbers)` unique value রাখে।
2. `[...set]` spread syntax দিয়ে Set-কে array-তে রূপান্তর করে।

### বাস্তব উদাহরণ — Unique categories

```
const categories = new Set<string>();

categories.add("Electronics");
categories.add("Accessories");
categories.add("Electronics");

console.log(categories.size); // 2

for (const category of categories) {
    console.log(category);
}
```

### Set-এর গুরুত্বপূর্ণ method

| Method          | কাজ                    |
| --------------- | ---------------------- |
| `add(value)`    | Value যোগ করে          |
| `has(value)`    | Value আছে কি না দেখে   |
| `delete(value)` | Value মুছে দেয়        |
| `clear()`       | সব value সরায়         |
| `size`          | Unique value-এর সংখ্যা |

মনে রাখবে, `Set` primitive value-এর ক্ষেত্রে সাধারণত duplicate বাদ দেওয়ার জন্য সহজ। কিন্তু object-এর ক্ষেত্রে আলাদা object reference-কে শুধু একই property আছে বলে duplicate ধরে না।

```
const users = new Set([
    { id: 1 },
    { id: 1 }
]);

console.log(users.size); // 2
```

দুটি object-এর data একই হলেও তারা আলাদা object reference।

## 9. React-এ typed collections

React-এ API থেকে আসা list render করার সময় typed array ব্যবহার করবে।

```
type Product = {
    id: number;
    name: string;
    price: number;
};

type ProductListProps = {
    products: readonly Product[];
};

function ProductList({ products }: ProductListProps) {
    return (
        <ul>
            {products.map((product) => (
                <li key={product.id}>
                    {product.name} — ৳{product.price}
                </li>
            ))}
        </ul>
    );
}

export default ProductList;
```

এখানে `readonly Product[]` বোঝায় component-এর ভেতরে `products` array-কে পরিবর্তন করা যাবে না। `map()` দিয়ে list render করা যায়, কারণ এটি array-কে mutate করে না।

Parent component থেকে:

```
import ProductList from "./ProductList";

const products = [
    { id: 1, name: "Keyboard", price: 1500 },
    { id: 2, name: "Mouse", price: 700 },
    { id: 3, name: "Monitor", price: 12000 }
];

function App() {
    return <ProductList products={products} />;
}

export default App;
```

### React state-এর সঙ্গে Set

ধরা যাক, একটি product-কে favorite হিসেবে mark করতে চাও। `Set` ব্যবহার করা যায়, কিন্তু React state update করার সময় নতুন `Set` তৈরি করা উচিত, যাতে React পরিবর্তনটি শনাক্ত করতে পারে।

```
import { useState } from "react";

function Favorites() {
    const [favoriteIds, setFavoriteIds] = useState<Set<number>>(
        () => new Set()
    );

    const toggleFavorite = (id: number): void => {
        setFavoriteIds((previous) => {
            const next = new Set(previous);

            if (next.has(id)) {
                next.delete(id);
            } else {
                next.add(id);
            }

            return next;
        });
    };

    return (
        <div>
            <button onClick={() => toggleFavorite(101)}>
                Toggle product 101
            </button>

            <p>
                {favoriteIds.has(101) ? "Favorited" : "Not favorited"}
            </p>
        </div>
    );
}

export default Favorites;
```

এখানে আগের `Set`-কে সরাসরি mutate না করে copy তৈরি করা হয়েছে। React state-এর ক্ষেত্রে এটি গুরুত্বপূর্ণ।

## 10. Practical project — Typed Product Inventory

এবার সবকিছু একসঙ্গে ব্যবহার করে একটি ছোট inventory system বানাও।

`src/main.ts`:

```

type Product = {
    readonly id: number;
    name: string;
    price: number;
    category: string;
    stock: number;
};

const products: readonly Product[] = [
    { id: 101, name: "Keyboard", price: 1500, category: "Accessories", stock: 10 },
    { id: 102, name: "Mouse", price: 700, category: "Accessories", stock: 0 },
    { id: 103, name: "Monitor", price: 12000, category: "Displays", stock: 5 },
    { id: 104, name: "Webcam", price: 2500, category: "Accessories", stock: 3 }
];

function getAvailableProducts(
    items: readonly Product[]
): Product[] {
    return items.filter((product) => product.stock > 0);
}

function getTotalInventoryValue(
    items: readonly Product[]
): number {
    return items.reduce(
        (total, product) => total + product.price * product.stock,
        0
    );
}

function getProductById(
    items: readonly Product[],
    id: number
): Product | undefined {
    return items.find((product) => product.id === id);
}

function getUniqueCategories(
    items: readonly Product[]
): string[] {
    return [...new Set(items.map((product) => product.category))];
}

const productMap = new Map<number, Product>(
    products.map((product) => [product.id, product])
);

console.log("Available products:", getAvailableProducts(products));
console.log("Inventory value:", getTotalInventoryValue(products));
console.log("Product 103:", getProductById(products, 103));
console.log("Categories:", getUniqueCategories(products));
console.log("Product from Map:", productMap.get(101));

```

চালাও:

```
npm run dev
```

এখানে আমরা ব্যবহার করেছি:

- `readonly Product[]` — মূল array পরিবর্তন না করে কাজ করা।
- `filter()` — stock আছে এমন product বের করা।
- `reduce()` — মোট inventory value হিসাব করা।
- `find()` — ID দিয়ে product খোঁজা।
- `Set` — unique category বের করা।
- `Map` — ID অনুযায়ী product lookup করা।

## 11. Practice checklist

### M01.11 Practice

0 / 8

Task 1 — Typed arrays

একটি number array তৈরি করে তার সব element-এর যোগফল বের করো।

Task 2 — Readonly array

একটি readonly Product array তৈরি করো এবং array-তে push করার চেষ্টা করে TypeScript error দেখো।

Task 3 — Tuple

একটি named Coordinate tuple তৈরি করো, যাতে latitude ও longitude থাকবে।

Task 4 — Rest tuple

একটি function তৈরি করো, যা প্রথমে message string এবং এরপর একাধিক number গ্রহণ করবে।

Task 5 — Array methods

Product array থেকে map দিয়ে নাম, filter দিয়ে available product, find দিয়ে ID lookup এবং reduce দিয়ে মোট value বের করো।

Task 6 — Map

User ID-কে key এবং User object-কে value হিসেবে রেখে Map তৈরি করো। get ও has পরীক্ষা করো।

Task 7 — Set

Duplicate category-এর array থেকে unique category বের করো।

Task 8 — React

Typed product array গ্রহণ করে map দিয়ে product list render করা component তৈরি করো।

## 12. Quiz — নিজেকে যাচাই করো

1\. \`number[]\` কী বোঝায়?

একটি number

number-এর array

number অথবা string

2\. \`readonly string[]\`-এ কোনটি করা যাবে না?

Element পড়া

Array-এর element push করা

Array-এ loop চালানো

3\. \`[number, string]\` কী ধরনের type?

Tuple

Map

Set

4\. \`find()\` match না পেলে কী return করতে পারে?

সব সময় null

undefined

সব সময় empty array

5\. \`Map\<number, string>\`-এর key ও value কী?

String key, number value

Number key, string value

দুটিই number

6\. \`Set\<number>\`-এর প্রধান বৈশিষ্ট্য কী?

একই primitive number বারবার unique entry হয়

একই value duplicate entry হিসেবে রাখা হয়

সব value string হয়ে যায়

7\. React state-এ Set update করার ভালো পদ্ধতি কোনটি?

পুরোনো Set mutate করে সেটিই return করা

নতুন Set copy করে update করা

State ব্যবহার না করা

উত্তর যাচাই করো

## Lesson summary

আজকের গুরুত্বপূর্ণ ধারণাগুলো:

- Typed arrays: `number[]`, `string[]`, `Array<T>`
- Readonly arrays: `readonly T[]`
- Tuples: নির্দিষ্ট অবস্থানের নির্দিষ্ট type
- Rest tuples: fixed এবং variable-length parameter structure
- Array methods: `map`, `filter`, `find`, `reduce`
- `Map<K, V>`: typed key-value collection
- `Set<T>`: unique values
- React: typed list rendering এবং immutable state update

পরবর্তী লেসন — M01.12: TypeScript Generics Deep Dive। সেখানে generic functions, generic types, generic interfaces, constraints (`extends`), `keyof`, generic defaults এবং reusable type-safe utility তৈরি করা শিখব।

-----------
# M01.12 — TypeScript Generics Deep Dive

এই লেসনে আমরা শিখব কীভাবে একই function, type, interface বা utility বিভিন্ন data type-এর জন্য ব্যবহার করা যায়, কিন্তু TypeScript-এর type safety বজায় থাকে।

React ও Next.js-এ reusable components, API responses, custom hooks এবং data tables তৈরি করার সময় Generics খুবই গুরুত্বপূর্ণ।

## 1. Generics কী এবং কেন প্রয়োজন?

ধরো, তুমি একটি function তৈরি করলে, যা কোনো value গ্রহণ করে সেটিই return করবে।

```
function getValue(value: number): number {
  return value;
}

console.log(getValue(100)); // 100
```

এটি শুধু `number` নিয়ে কাজ করে। String পাঠালে TypeScript error দেবে।

```
getValue("Hello"); // Error
```

এখন String, Number ও Boolean—সব ধরনের value গ্রহণ করার জন্য কী করবে?

### পদ্ধতি ১: `any` ব্যবহার

```
function getValue(value: any): any {
  return value;
}

const result = getValue("Hello");

console.log(result.toUpperCase()); // Hello
```

এটি কাজ করে, কিন্তু `any` ব্যবহারের ফলে TypeScript অনেক type error ধরতে পারে না।

### পদ্ধতি ২: Generics ব্যবহার

```
function getValue<T>(value: T): T {
  return value;
}

const numberValue = getValue(100);
const stringValue = getValue("Hello");
const booleanValue = getValue(true);

console.log(numberValue);  // 100
console.log(stringValue);  // Hello
console.log(booleanValue); // true
```

এখানে `T` হলো একটি type parameter—একটি placeholder, যার প্রকৃত type TypeScript নির্ধারণ করতে পারে।

- `getValue(100)` → `T` হলো `number`
- `getValue("Hello")` → `T` হলো `string`
- `getValue(true)` → `T` হলো `boolean`

`T` শুধু প্রচলিত নাম। তুমি চাইলে `ValueType`-ও লিখতে পারো।

```
function getValue<ValueType>(value: ValueType): ValueType {
  return value;
}
```

মূল পার্থক্য: `any` type information হারিয়ে ফেলতে পারে, কিন্তু Generics input-এর type ধরে রেখে output-এ সেই type ফিরিয়ে দেয়।

## 2. Generic Function Deep Dive

### 2.1 একাধিক type parameter

একটি function-এ একাধিক generic type ব্যবহার করা যায়।

```
function pair<A, B>(first: A, second: B): [A, B] {
  return [first, second];
}

const result1 = pair("Atiar", 25);
const result2 = pair(true, "Active");

console.log(result1); // ["Atiar", 25]
console.log(result2); // [true, "Active"]
```

এখানে:

- `A` প্রথম argument-এর type ধরে।
- `B` দ্বিতীয় argument-এর type ধরে।
- `[A, B]` হলো tuple return type।

TypeScript নিজেই type infer করতে পারে, তাই সাধারণত `pair<string, number>(...)` লিখতে হয় না।

### 2.2 Generic array function

```
function getFirst<T>(items: T[]): T | undefined {
  return items[0];
}

const firstNumber = getFirst([10, 20, 30]);
const firstName = getFirst(["Rahim", "Karim"]);

console.log(firstNumber); // 10
console.log(firstName);   // Rahim
console.log(getFirst([])); // undefined
```

`T | undefined` কেন?

কারণ array খালি হলে প্রথম element পাওয়া যাবে না। তাই return type-এ `undefined` রাখা হয়েছে।

### 2.3 Generic function-এ type স্পষ্ট করে দেওয়া

```
function identity<T>(value: T): T {
  return value;
}

const result = identity<number>(50);
const message = identity<string>("TypeScript");
```

এখানে `<number>` এবং `<string>` দিয়ে generic type স্পষ্টভাবে বলে দেওয়া হয়েছে। TypeScript inference ঠিকমতো কাজ করলে এটি ঐচ্ছিক।

### 2.4 Generic function-এর গুরুত্বপূর্ণ নিয়ম

Generic function-এ `T` ব্যবহার করলেই সব ধরনের operation করা যায় না।

```
function double<T>(value: T): T {
  // return value * 2; // Error
  return value;
}
```

কারণ `T` হতে পারে `string`, `boolean`, অথবা অন্য কোনো type। TypeScript জানে না যে `value` অবশ্যই number।

যদি number নিয়েই কাজ করতে চাও, সাধারণ function-ই যথেষ্ট:

```
function double(value: number): number {
  return value * 2;
}
```

আর যদি generic রাখতে চাও, তাহলে type constraint দিতে হবে—এটি পরের অংশে শিখব।

## 3. Generic Type তৈরি করা

Generics শুধু function-এর জন্য নয়; `type` alias-এর মধ্যেও ব্যবহার করা যায়।

### 3.1 Reusable API response type

ধরো, তোমার application-এ বিভিন্ন API থেকে data আসে। প্রতিটি response-এর structure একই, কিন্তু `data`-এর type আলাদা।

```
type ApiResponse<T> = {
  success: boolean;
  message: string;
  data: T;
};
```

এখন একই type বিভিন্ন data-তে ব্যবহার করো:

```
type User = {
  id: number;
  name: string;
  email: string;
};

type Product = {
  id: number;
  title: string;
  price: number;
};

const userResponse: ApiResponse<User> = {
  success: true,
  message: "User loaded",
  data: {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com",
  },
};

const productResponse: ApiResponse<Product> = {
  success: true,
  message: "Product loaded",
  data: {
    id: 101,
    title: "Keyboard",
    price: 1200,
  },
};
```

একই `ApiResponse<T>` type দিয়ে User ও Product—দুই ধরনের response তৈরি হলো।

এখন ভুল type দিলে TypeScript error দেখাবে:

```
const invalidResponse: ApiResponse<User> = {
  success: true,
  message: "Loaded",
  data: {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com",
    // age: "twenty-five", // User type-এ নেই
  },
};
```

`ApiResponse<User>` অর্থ হলো response-এর `data` property অবশ্যই `User` type-এর হবে।

### 3.2 Generic type-এর মধ্যে array

```
type ListResponse<T> = {
  count: number;
  results: T[];
};

const users: ListResponse<User> = {
  count: 2,
  results: [
    { id: 1, name: "Rahim", email: "rahim@example.com" },
    { id: 2, name: "Karim", email: "karim@example.com" },
  ],
};
```

এখন `ListResponse<Product>` ব্যবহার করলে `results` হবে `Product[]`।

### 3.3 Pagination response

বাস্তব backend API-তে pagination-এর জন্য এই pattern কাজে লাগে।

```
type PaginatedResponse<T> = {
  count: number;
  next: string | null;
  previous: string | null;
  results: T[];
};

const productPage: PaginatedResponse<Product> = {
  count: 100,
  next: "/api/products/?page=2",
  previous: null,
  results: [
    { id: 1, title: "Mouse", price: 500 },
    { id: 2, title: "Keyboard", price: 1200 },
  ],
};
```

Django REST Framework-এর pagination configuration অনুযায়ী response structure ভিন্ন হতে পারে। এই type-টি সেই নির্দিষ্ট structure-এর উদাহরণ; তোমার backend-এর actual response অনুযায়ী type ঠিক করবে।

## 4. Generic Interface

`interface`-এর সঙ্গেও Generics ব্যবহার করা যায়।

```
interface Box<T> {
  value: T;
}

const numberBox: Box<number> = {
  value: 100,
};

const stringBox: Box<string> = {
  value: "Hello TypeScript",
};
```

এখানে `Box<T>` হলো reusable interface।

### 4.1 Generic interface with multiple properties

```
interface Repository<T> {
  items: T[];

  getByIndex(index: number): T | undefined;

  add(item: T): void;
}
```

এখন `Repository<Product>` হলে এর `items` হবে `Product[]`, এবং `add()`-এ শুধু Product গ্রহণ করা যাবে।

একটি বাস্তব implementation:

```
type StoreProduct = {
  id: number;
  name: string;
  price: number;
};

class ProductRepository implements Repository<StoreProduct> {
  items: StoreProduct[] = [];

  getByIndex(index: number): StoreProduct | undefined {
    return this.items[index];
  }

  add(item: StoreProduct): void {
    this.items.push(item);
  }
}

const repository = new ProductRepository();

repository.add({
  id: 1,
  name: "Mouse",
  price: 500,
});

console.log(repository.getByIndex(0));
```

`Repository<T>`-এর সুবিধা হলো, একই interface দিয়ে Product, User বা অন্য entity-এর repository-এর contract নির্ধারণ করা যায়।

### 4.2 Generic type বনাম Generic interface

| বিষয়                     | Generic type                                 | Generic interface                         |
| ------------------------ | -------------------------------------------- | ----------------------------------------- |
| উদাহরণ                   | `type Box<T> = { value: T }`                 | `interface Box<T> { value: T }`           |
| Object shape             | হ্যাঁ                                        | হ্যাঁ                                     |
| Union/intersection alias | খুব সুবিধাজনক                                | সরাসরি alias-এর মতো নয়                    |
| `implements`             | Type alias-এর object shape implement করা যায় | খুব প্রচলিত ব্যবহার                       |
| Declaration merging      | না                                           | হ্যাঁ, একই নামের interface merge হতে পারে |

শুরুতে মনে রাখবে: object structure-এর জন্য দুটোই ব্যবহার করা যায়। কোনটি নেবে, তা project-এর design ও প্রয়োজনের ওপর নির্ভর করে।

## 5. Generic Constraints — `extends`

আগের উদাহরণে দেখেছি, `T` যেকোনো type হতে পারে। কিন্তু কখনো function-কে নির্দিষ্ট বৈশিষ্ট্য থাকা data দিতে হয়।

ধরো, তোমার function-কে এমন object দেওয়া হবে, যাতে `id` অবশ্যই থাকবে।

### 5.1 Constraint ছাড়া

```
function printId<T>(item: T): void {
  // console.log(item.id); // Error
}
```

TypeScript জানে না `T`-এর মধ্যে `id` property আছে কি না।

### 5.2 Constraint দিয়ে সমাধান

```
function printId<T extends { id: number }>(item: T): void {
  console.log(item.id);
}

printId({ id: 10, name: "Keyboard" });
printId({ id: 20, active: true });

// Error: id নেই
// printId({ name: "Mouse" });
```

`T extends { id: number }` অর্থ হলো, `T`-কে এমন type হতে হবে যা `{ id: number }`-এর শর্ত পূরণ করে।

এখানে `T` শুধু `{ id: number }`-এ সীমাবদ্ধ নয়; এতে `name`, `price` বা অন্য property-ও থাকতে পারে।

### 5.3 `extends` মানে inheritance-ই নয়

Generics-এ `extends` অনেক সময় constraint বোঝায়:

```
function getLength<T extends { length: number }>(
  value: T
): number {
  return value.length;
}

getLength("TypeScript");       // 10
getLength([10, 20, 30]);       // 3
getLength({ length: 5 });      // 5

// Error: length property নেই
// getLength(100);
```

এখানে String, Array এবং `{ length: number }` object—সবই শর্ত পূরণ করছে।

## 6. `keyof` — Object-এর key থেকে type তৈরি করা

`keyof` কোনো object type-এর property names-গুলোকে union type হিসেবে বের করে।

```
type UserProfile = {
  id: number;
  name: string;
  email: string;
};

type UserKeys = keyof UserProfile;
```

এখন `UserKeys` হলো:

```
type UserKeys = "id" | "name" | "email";
```

অর্থাৎ, শুধু এই তিনটি property name-ই বৈধ।

```
let key: keyof UserProfile;

key = "name";  // Valid
key = "email"; // Valid

// key = "age"; // Error
```

### 6.1 `keyof` এবং Generics একসঙ্গে

এবার একটি reusable function তৈরি করি, যা object এবং তার যেকোনো বৈধ key গ্রহণ করে value return করবে।

```
function getProperty<T, K extends keyof T>(
  object: T,
  key: K
): T[K] {
  return object[key];
}
```

এটি একটু মনোযোগ দিয়ে বোঝো:

- `T` হলো object-এর type।
- `K` হলো key-এর type।
- `K extends keyof T` নিশ্চিত করে যে key-টি object-এ আছে।
- `T[K]` হলো ওই নির্দিষ্ট key-এর value type।

ব্যবহার:

```
const user = {
  id: 101,
  name: "Atiar",
  isActive: true,
};

const userName = getProperty(user, "name");
const userId = getProperty(user, "id");
const active = getProperty(user, "isActive");

console.log(userName); // "Atiar"
console.log(userId);   // 101
console.log(active);   // true

// Error: "age" key নেই
// getProperty(user, "age");
```

TypeScript inference অনুযায়ী:

- `userName`-এর type `string`
- `userId`-এর type `number`
- `active`-এর type `boolean`

এই utility-টি গুরুত্বপূর্ণ, কারণ এতে আলাদা করে প্রতিটি property-এর জন্য function লিখতে হচ্ছে না।

## 7. Generic Default Parameters

কোনো generic type ব্যবহার করার সময় সবসময় type argument দিতে হবে—এমন নয়। Default type নির্ধারণ করা যায়।

### 7.1 Generic type-এর default

```
interface ApiResult<T = string> {
  data: T;
  success: boolean;
}
```

এখানে `T = string` মানে, type argument না দিলে `T` হবে `string`।

```
const messageResult: ApiResult = {
  data: "Success",
  success: true,
};

const countResult: ApiResult<number> = {
  data: 100,
  success: true,
};
```

প্রথমটিতে `ApiResult` নিজে থেকেই `ApiResult<string>` হিসেবে কাজ করছে। দ্বিতীয়টিতে স্পষ্টভাবে `number` দেওয়া হয়েছে।

### 7.2 Generic function-এর default

```
function createValue<T = string>(value: T): T {
  return value;
}

const first = createValue("Hello"); // string
const second = createValue<number>(100); // number
```

এখানে একটি গুরুত্বপূর্ণ বিষয়: default type মূলত type argument বাদ দিলে কাজে লাগে। Argument থেকে TypeScript অন্য type infer করতে পারলে সেটি ব্যবহার হতে পারে।

```
const third = createValue(true); // boolean
```

### 7.3 একাধিক generic parameter-এর default

```
type ApiResultWithError<T, E = string> = {
  data: T;
  error: E | null;
};

const successResult: ApiResultWithError<User> = {
  data: {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com",
  },
  error: null,
};

type ValidationError = {
  field: string;
  message: string;
};

const failedResult: ApiResultWithError<User, ValidationError> = {
  data: {
    id: 1,
    name: "Atiar",
    email: "atiar@example.com",
  },
  error: {
    field: "email",
    message: "Invalid email",
  },
};
```

এখানে `E` default হিসেবে `string`। কিন্তু custom `ValidationError` type-ও দেওয়া যায়।

## 8. Reusable Type-Safe Utilities তৈরি করা

এখন পর্যন্ত শেখা বিষয়গুলো দিয়ে কিছু practical utility তৈরি করি।

### 8.1 `getById()` — Generic search utility

```
type Identifiable = {
  id: number;
};

function getById<T extends Identifiable>(
  items: readonly T[],
  id: number
): T | undefined {
  return items.find((item) => item.id === id);
}

type ProductItem = {
  id: number;
  name: string;
  price: number;
};

const products: ProductItem[] = [
  { id: 1, name: "Mouse", price: 500 },
  { id: 2, name: "Keyboard", price: 1200 },
];

const product = getById(products, 2);

console.log(product); // { id: 2, name: "Keyboard", price: 1200 }
```

এই function-টি Product ছাড়াও User বা অন্য যেকোনো object-এর array-তে ব্যবহার করা যায়, যদি সেই object-এ `id: number` থাকে।

```
type Customer = {
  id: number;
  name: string;
  phone: string;
};

const customers: Customer[] = [
  { id: 1, name: "Rahim", phone: "01700000000" },
];

const customer = getById(customers, 1);
```

`T` থাকার কারণে return type `ProductItem | undefined` অথবা `Customer | undefined` হবে। `any` প্রয়োজন নেই।

### 8.2 `Result<T, E>` — Success ও Error type

API, validation বা application logic-এর result-কে type-safeভাবে প্রকাশ করতে এই pattern কাজে লাগে।

```
type Result<T, E> =
  | { success: true; data: T }
  | { success: false; error: E };

type AppError = {
  message: string;
  code: number;
};

function divide(a: number, b: number): Result<number, AppError> {
  if (b === 0) {
    return {
      success: false,
      error: {
        message: "Cannot divide by zero",
        code: 400,
      },
    };
  }

  return {
    success: true,
    data: a / b,
  };
}

const result = divide(10, 2);

if (result.success) {
  console.log(result.data);
} else {
  console.log(result.error.message);
}
```

এখানে `Result<T, E>` একটি generic discriminated union।

- `success: true` হলে `data` পাওয়া যায়।
- `success: false` হলে `error` পাওয়া যায়।

TypeScript `success` property দেখে সঠিক branch-এর type বুঝতে পারে।

### 8.3 Reusable `pick()` utility

কোনো object থেকে নির্দিষ্ট property বেছে নেওয়া:

```
function pick<T, K extends keyof T>(
  object: T,
  keys: readonly K[]
): Pick<T, K> {
  const result = {} as Pick<T, K>;

  for (const key of keys) {
    result[key] = object[key];
  }

  return result;
}

const profile = {
  id: 1,
  name: "Atiar",
  email: "atiar@example.com",
  password: "secret",
};

const publicProfile = pick(profile, ["id", "name"]);

console.log(publicProfile);
// { id: 1, name: "Atiar" }
```

এখানে `Pick<T, K>` হলো TypeScript-এর built-in utility type। এটি `T` থেকে শুধু `K`-তে উল্লেখ করা property-গুলো রাখে।

`publicProfile`-এর type হবে:

```
{
  id: number;
  name: string;
}
```

নিরাপত্তার কথা: এই utility শুধু object থেকে property বেছে নেয়। এটি নিজে থেকে password নিরাপদে মুছে ফেলা, API response validate করা বা authorization নিশ্চিত করার বিকল্প নয়। বাস্তব project-এ sensitive field বাদ দেওয়ার জন্য স্পষ্ট DTO/serializer ব্যবহার করা ভালো।

## 9. React + TypeScript-এ Generics

React-এ Generics সবচেয়ে কাজে লাগে যখন reusable component বা hook বিভিন্ন ধরনের data নিয়ে কাজ করবে।

### 9.1 Generic `DataTable` component

ধরো, একই table component দিয়ে Users এবং Products দেখাতে চাও।

`src/components/DataTable.tsx`

```
type DataTableProps<T> = {
  data: T[];
  getKey: (item: T) => string | number;
  renderRow: (item: T) => React.ReactNode;
};

export function DataTable<T>({
  data,
  getKey,
  renderRow,
}: DataTableProps<T>) {
  return (
    <div>
      {data.map((item) => (
        <div key={getKey(item)}>
          {renderRow(item)}
        </div>
      ))}
    </div>
  );
}
```

এখানে `DataTable<T>` বিভিন্ন data type গ্রহণ করতে পারে। `renderRow` প্রতিটি item-কে React UI-তে রূপান্তর করে।

`src/App.tsx`

```
import { DataTable } from "./components/DataTable";

type User = {
  id: number;
  name: string;
  email: string;
};

type Product = {
  id: number;
  title: string;
  price: number;
};

const users: User[] = [
  { id: 1, name: "Atiar", email: "atiar@example.com" },
  { id: 2, name: "Rahim", email: "rahim@example.com" },
];

const products: Product[] = [
  { id: 101, title: "Keyboard", price: 1200 },
  { id: 102, title: "Mouse", price: 500 },
];

export default function App() {
  return (
    <main>
      <h2>Users</h2>

      <DataTable
        data={users}
        getKey={(user) => user.id}
        renderRow={(user) => (
          <p>
            {user.name} — {user.email}
          </p>
        )}
      />

      <h2>Products</h2>

      <DataTable
        data={products}
        getKey={(product) => product.id}
        renderRow={(product) => (
          <p>
            {product.title} — ৳{product.price}
          </p>
        )}
      />
    </main>
  );
}
```

এখানে একই component ব্যবহার করে দুই ধরনের data দেখানো হচ্ছে।

Generics-এর সুবিধা:

- আলাদা `UserTable` ও `ProductTable` component বানাতে হচ্ছে না।
- `user.name` বৈধ, কিন্তু `user.price` ভুল হলে TypeScript ধরবে।
- `product.price` বৈধ, কিন্তু `product.email` ভুল হলে TypeScript ধরবে।

### 9.2 Generic custom hook

এবার একটি reusable hook তৈরি করি, যা যেকোনো type-এর array state হিসেবে ব্যবহার করতে পারে।

`src/hooks/useItems.ts`

```
import { useState } from "react";

export function useItems<T>(initialItems: T[] = []) {
  const [items, setItems] = useState<T[]>(initialItems);

  function addItem(item: T) {
    setItems((previous) => [...previous, item]);
  }

  function removeAt(index: number) {
    setItems((previous) =>
      previous.filter((_, i) => i !== index)
    );
  }

  return {
    items,
    addItem,
    removeAt,
  };
}
```

ব্যবহার:

```
import { useItems } from "./hooks/useItems";

type Task = {
  id: number;
  title: string;
};

export default function TaskList() {
  const { items, addItem, removeAt } = useItems<Task>([
    { id: 1, title: "Learn Generics" },
  ]);

  return (
    <div>
      <button
        onClick={() =>
          addItem({ id: 2, title: "Build a project" })
        }
      >
        Add task
      </button>

      {items.map((task, index) => (
        <p key={task.id}>
          {task.title}
          <button onClick={() => removeAt(index)}>
            Remove
          </button>
        </p>
      ))}
    </div>
  );
}
```

এখানে `useItems<Task>()` দিলে hook-এর state হবে `Task[]`, এবং `addItem()`-এ `Task` ছাড়া অন্য ধরনের item গ্রহণ করা হবে না।

React-এর Generics ব্যবহারের সময় মনে রাখবে: generic type compile-time-এ type safety দেয়। Runtime-এ API থেকে আসা data যাচাই করার কাজ এটি নিজে থেকে করে না।

## 10. TypeScript built-in Generic Utility Types

TypeScript-এ আগে থেকেই কিছু generic utility type রয়েছে। এগুলো জানা থাকলে নিজে থেকে সবকিছু বানাতে হয় না।

ধরো, আমাদের এই type আছে:

```
type User = {
  id: number;
  name: string;
  email: string;
  age: number;
};
```

### `Partial<T>` — সব property optional

```
type UserUpdate = Partial<User>;

const update: UserUpdate = {
  name: "Atiar",
};
```

Update/PATCH request-এ কাজে লাগে।

### `Pick<T, K>` — নির্দিষ্ট property নির্বাচন

```
type UserSummary = Pick<User, "id" | "name">;
```

### `Omit<T, K>` — নির্দিষ্ট property বাদ

```
type PublicUser = Omit<User, "email">;
```

### `Required<T>` — সব property required

```
type CompleteUser = Required<Partial<User>>;
```

### `Record<K, V>` — key-value structure

```
type Role = "admin" | "user" | "moderator";

const permissions: Record<Role, boolean> = {
  admin: true,
  user: false,
  moderator: true,
};
```

এখানে প্রতিটি role-এর জন্য boolean value দিতে হবে।

### `Readonly<T>` — property read-only

```
const userInfo: Readonly<User> = {
  id: 1,
  name: "Atiar",
  email: "atiar@example.com",
  age: 25,
};

// userInfo.name = "Rahim"; // Error
```

এগুলো নিজেরাও generic utility type। যেমন `Partial<User>`-এ `User` হলো generic type argument।

## 11. সম্পূর্ণ Runnable Practice Project

এখন সবকিছু একটি ছোট TypeScript project-এ ব্যবহার করো।

### Folder structure

```
typescript-course/
├── src/
│   └── main.ts
├── package.json
└── tsconfig.json
```

`src/main.ts`

```
type Entity = {
  id: number;
};

type ApiResponse<T> = {
  success: boolean;
  data: T;
};

type Product = Entity & {
  name: string;
  price: number;
  stock: number;
};

function getById<T extends Entity>(
  items: readonly T[],
  id: number
): T | undefined {
  return items.find((item) => item.id === id);
}

function getProperty<T, K extends keyof T>(
  object: T,
  key: K
): T[K] {
  return object[key];
}

function getTotalValue<T extends { price: number; stock: number }>(
  items: readonly T[]
): number {
  return items.reduce(
    (total, item) => total + item.price * item.stock,
    0
  );
}

const products: Product[] = [
  { id: 1, name: "Keyboard", price: 1200, stock: 5 },
  { id: 2, name: "Mouse", price: 500, stock: 10 },
  { id: 3, name: "Monitor", price: 15000, stock: 2 },
];

const response: ApiResponse<Product[]> = {
  success: true,
  data: products,
};

const selectedProduct = getById(response.data, 2);

console.log("Selected product:", selectedProduct);

if (selectedProduct) {
  const name = getProperty(selectedProduct, "name");
  console.log("Product name:", name);
}

console.log("Total inventory value:", getTotalValue(products));
```

### Run করার নিয়ম

```
npm run dev
```

অথবা compile করে চালাও:

```
npm run build
npm start
```

আগের লেসনে তৈরি করা `package.json`-এ এই scripts থাকলে command দুটি কাজ করবে।

Expected output-এর গুরুত্বপূর্ণ অংশ:

```
Selected product: { id: 2, name: 'Mouse', price: 500, stock: 10 }
Product name: Mouse
Total inventory value: 41000
```

হিসাব: \\(1200 \times 5 + 500 \times 10 + 15000 \times 2 = 41000\\)।

এখানে তুমি ব্যবহার করেছ:

- `ApiResponse<T>` — generic type
- `T extends Entity` — generic constraint
- `K extends keyof T` — type-safe property access
- `T[K]` — নির্দিষ্ট property-এর value type
- `T extends { price: number; stock: number }` — নির্দিষ্ট properties-সহ reusable calculation

## 12. Practice Tasks

নিজে code লিখে সমাধান করার চেষ্টা করো। এখনই উত্তর না দেখে চেষ্টা করলে Generics ভালোভাবে শিখতে পারবে।

## Practice checklist

0 / 7 complete

Task 1 — Generic identity

identity\<T>(value: T): T function তৈরি করো। Number, String এবং Boolean দিয়ে পরীক্ষা করো।

Task 2 — First element

getFirst\<T>(items: T[]): T | undefined তৈরি করো। Empty array-এর behaviour পরীক্ষা করো।

Task 3 — Generic interface

Repository\<T> তৈরি করো, যাতে items, add(item) এবং getByIndex(index) থাকে।

Task 4 — Constraint

getById\<T extends { id: number }>() তৈরি করো। Product ও User array-তে ব্যবহার করো।

Task 5 — keyof

getProperty\<T, K extends keyof T>() তৈরি করো। বৈধ ও অবৈধ key দিয়ে পরীক্ষা করো।

Task 6 — Pagination

PaginatedResponse\<T> তৈরি করো, যেখানে count, results, next ও previous থাকবে।

Task 7 — React

DataTable\<T> component তৈরি করো এবং User ও Product data দিয়ে render করো।

## 13. Quiz — Generics বুঝেছ কি না পরীক্ষা করো

1\. Generics-এর প্রধান সুবিধা কী?

সব type checking বন্ধ করা

একই implementation-এ type information বজায় রাখা

শুধু number নিয়ে কাজ করা

2\. \`function first\<T>(items: T[]): T\`-এ T কী?

শুধু string type

একটি type parameter

একটি JavaScript variable

3\. \`T extends { id: number }\` কী নিশ্চিত করে?

T-তে id number হতে হবে

T-তে শুধু id থাকবে

T সবসময় number হবে

4\. \`keyof User\` কী দেয়?

User-এর property values

User-এর property key-গুলোর union

User-এর সব method চালায়

5\. \`ApiResponse\<Product[]>\`-এ data-এর type কী?

Product

Product[]

any

6\. Generic default \`T = string\` কী বোঝায়?

T সবসময় string

type argument বাদ গেলে default string

string কখনো দেওয়া যাবে না

Check answers

## 14. এই লেসনের সারসংক্ষেপ

| বিষয়                | মনে রাখার নিয়ম                             |
| ------------------- | ------------------------------------------ |
| Generic parameter   | `<T>`                                      |
| Generic function    | `function identity<T>(value: T): T`        |
| Generic type        | `ApiResponse<T>`                           |
| Generic interface   | `Repository<T>`                            |
| Constraint          | `T extends SomeType`                       |
| Object keys         | `keyof T`                                  |
| Property value type | `T[K]`                                     |
| Generic default     | `<T = string>`                             |
| Built-in utility    | `Partial<T>`, `Pick<T, K>`, `Record<K, V>` |

তোমার লক্ষ্য: শুধু syntax মুখস্থ নয়—এমন reusable code তৈরি করা, যা User, Product, API response এবং React component-এর মতো ভিন্ন ভিন্ন data-তে type-safeভাবে কাজ করে।

পরের লেসন হবে M01.13 — TypeScript Advanced Types Deep Dive: `typeof`, indexed access types, mapped types, conditional types, `infer` এবং template literal types।

--------
# M01.13 — TypeScript Advanced Types Deep Dive

এই লেসনে আমরা TypeScript-এর এমন কিছু feature শিখব, যেগুলো ব্যবহার করে existing code থেকেই নতুন type তৈরি করা যায়। এতে বারবার একই type লিখতে হয় না এবং বড় React/Next.js project maintain করা সহজ হয়।

আজকের বিষয়গুলো:

1. `typeof` — value থেকে type বের করা
2. Indexed Access Types — নির্দিষ্ট property-এর type বের করা
3. Mapped Types — existing type-এর property-গুলো transform করা
4. Conditional Types — condition অনুযায়ী type নির্ধারণ
5. `infer` — type-এর ভেতর থেকে type extract করা
6. Template Literal Types — string pattern থেকে type তৈরি
7. বাস্তব project-এ সবগুলো একসঙ্গে ব্যবহার

## 1. `typeof` — Value থেকে Type তৈরি

JavaScript-এ `typeof` দিয়ে runtime-এ value-এর ধরন পরীক্ষা করো:

```
console.log(typeof "Hello"); // "string"
console.log(typeof 100);     // "number"
console.log(typeof true);    // "boolean"
```

TypeScript-এ `typeof` type position-এ ব্যবহার করে কোনো variable বা object থেকে তার type নেওয়া যায়।

### 1.1 Object থেকে type তৈরি

```
const user = {
  id: 1,
  name: "Atiar",
  email: "atiar@example.com",
  isActive: true,
};

type User = typeof user;
```

এখন `User` type-এ `user` object-এর inferred structure থাকবে:

```
type User = {
  id: number;
  name: string;
  email: string;
  isActive: boolean;
};
```

অর্থাৎ object একবার লিখেছ, তার structure আবার হাতে লিখতে হয়নি।

```
const anotherUser: User = {
  id: 2,
  name: "Rahim",
  email: "rahim@example.com",
  isActive: false,
};
```

`typeof user` একটি type expression। এটি runtime-এ `user`-কে type-এ convert করে না; TypeScript compile করার সময় inferred type ব্যবহার করে।

### 1.2 Configuration object-এর type তৈরি

ধরো, তোমার application-এ API configuration আছে:

```
const config = {
  apiUrl: "https://api.example.com",
  timeout: 5000,
  retryCount: 3,
};

type AppConfig = typeof config;
```

এখন `AppConfig` দিয়ে অন্য configuration object type-check করা যাবে।

### 1.3 `as const` এবং `typeof`

সাধারণ `const` object-এর property-গুলো সাধারণত `string`, `number` ইত্যাদি হিসেবে infer হয়। নির্দিষ্ট literal type চাইলে `as const` ব্যবহার করো।

```
const STATUS = {
  PENDING: "pending",
  SUCCESS: "success",
  FAILED: "failed",
} as const;

type Status = typeof STATUS[keyof typeof STATUS];
```

এখন `Status` হবে:

```
type Status = "pending" | "success" | "failed";
```

এই expression-টি একটু ভেঙে দেখি:

- `typeof STATUS` — object-এর type।
- `keyof typeof STATUS` — `"PENDING" | "SUCCESS" | "FAILED"`।
- `typeof STATUS[keyof typeof STATUS]` — সব property-এর value type-এর union।

```
let currentStatus: Status = "pending";

currentStatus = "success"; // Valid

// currentStatus = "unknown"; // Error
```

কখন ব্যবহার করবে? Status, role, route names, configuration এবং constant object থেকে type তৈরি করতে।

## 2. Indexed Access Types — `T[K]`

আগের Generics লেসনে আমরা `T[K]` দেখেছি। এখন এটিকে আলাদাভাবে বুঝব।

Indexed Access Type দিয়ে কোনো type-এর নির্দিষ্ট property-এর type নেওয়া যায়।

```
type Product = {
  id: number;
  name: string;
  price: number;
  available: boolean;
};

type ProductName = Product["name"];
type ProductPrice = Product["price"];
type ProductAvailability = Product["available"];
```

ফলাফল:

```
type ProductName = string;
type ProductPrice = number;
type ProductAvailability = boolean;
```

### 2.1 একাধিক key থেকে union type

```
type ProductSummary = Product["name" | "price"];
```

ফলাফল:

```
type ProductSummary = string | number;
```

কারণ `name` হলো `string`, আর `price` হলো `number`।

### 2.2 Array-এর element type বের করা

ধরো:

```
const products = [
  { id: 1, name: "Mouse", price: 500 },
  { id: 2, name: "Keyboard", price: 1200 },
];

type ProductItem = (typeof products)[number];
```

`ProductItem` হবে array-এর element-এর inferred type:

```
type ProductItem = {
  id: number;
  name: string;
  price: number;
};
```

এখানে:

- `typeof products` array-এর type নেয়।
- `[number]` array-এর যেকোনো numeric index-এ থাকা element-এর type নেয়।

### 2.3 Nested property-এর type

```
type Order = {
  id: number;
  customer: {
    name: string;
    email: string;
  };
};

type Customer = Order["customer"];
type CustomerEmail = Order["customer"]["email"];
```

ফলাফল:

```
type Customer = {
  name: string;
  email: string;
};

type CustomerEmail = string;
```

### 2.4 Reusable type extraction

```
type User = {
  id: number;
  profile: {
    displayName: string;
    age: number;
  };
};

type Profile = User["profile"];
type DisplayName = User["profile"]["displayName"];
```

এভাবে একই structure আবার লিখতে হয় না। তবে কোনো property optional হলে বা union type-এর মধ্যে property না থাকলে, access-এর type-এ `undefined` বা অন্য type যুক্ত হতে পারে—সেটি actual type-এর ওপর নির্ভর করে।

## 3. Mapped Types — Existing Type Transform করা

Mapped Types দিয়ে existing type-এর প্রতিটি property-এর ওপর কাজ করে নতুন type তৈরি করা যায়।

ধরো, তোমার একটি `User` type আছে:

```
type User = {
  id: number;
  name: string;
  email: string;
};
```

এখন তুমি এমন একটি type চাও, যেখানে সব property optional হবে। প্রতিটি property হাতে লিখতে হবে না।

### 3.1 Mapped Type-এর basic syntax

```
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};
```

এটি কী করছে?

- `keyof T` — `T`-এর সব key বের করে।
- `K in keyof T` — প্রতিটি key-এর ওপর iterate করে।
- `T[K]` — ওই key-এর value type নেয়।
- `?` — property optional করে।

ব্যবহার:

```
type User = {
  id: number;
  name: string;
  email: string;
};

type UserUpdate = MyPartial<User>;

const update: UserUpdate = {
  name: "Atiar",
};
```

`UserUpdate` হবে:

```
type UserUpdate = {
  id?: number;
  name?: string;
  email?: string;
};
```

এটি TypeScript-এর built-in `Partial<T>`-এর একটি সহজ সংস্করণ।

### 3.2 সব property `readonly` করা

```
type MyReadonly<T> = {
  readonly [K in keyof T]: T[K];
};

type Product = {
  id: number;
  name: string;
  price: number;
};

type ReadonlyProduct = MyReadonly<Product>;
```

এখন:

```
const product: ReadonlyProduct = {
  id: 1,
  name: "Mouse",
  price: 500,
};

// product.price = 600; // Error
```

`readonly` এখানে compile-time type checking-এ পরিবর্তন ঠেকায়; এটি object-কে runtime-এ freeze করে না।

### 3.3 সব property-এর type পরিবর্তন করা

ধরো, API থেকে আসা object-এর প্রতিটি value-কে string হিসেবে প্রকাশ করতে চাও।

```
type StringifyValues<T> = {
  [K in keyof T]: string;
};

type Product = {
  id: number;
  name: string;
  price: number;
};

type ProductAsStrings = StringifyValues<Product>;
```

ফলাফল:

```
type ProductAsStrings = {
  id: string;
  name: string;
  price: string;
};
```

এই type শুধু type-level transformation। এটি কোনো runtime value-কে নিজে থেকে string-এ convert করে না।

### 3.4 Property-এর optional/readonly modifier নিয়ন্ত্রণ

Mapped Types-এ modifier যোগ বা বাদ দেওয়া যায়।

```
type User = {
  readonly id: number;
  name?: string;
};
```

Readonly ও optional modifier বাদ দিতে:

```
type MutableRequired<T> = {
  -readonly [K in keyof T]-?: T[K];
};

type CleanUser = MutableRequired<User>;
```

ফলাফল:

```
type CleanUser = {
  id: number;
  name: string;
};
```

এখানে:

- `-readonly` — readonly modifier বাদ দেয়।
- `-?` — optional modifier বাদ দেয়।
- `+readonly` বা `+?` দিয়ে modifier যোগ করা যায়; `+` সাধারণত বাদ দিলেও একই অর্থ থাকে।

### 3.5 `Record<K, V>`-এর সঙ্গে সম্পর্ক

`Record<K, V>`-ও একটি mapped-type ভিত্তিক built-in utility।

```
type Role = "admin" | "editor" | "user";

type RolePermissions = Record<Role, boolean>;

const permissions: RolePermissions = {
  admin: true,
  editor: true,
  user: false,
};
```

এখানে প্রতিটি Role-এর জন্য একটি boolean value আবশ্যক।

কখন ব্যবহার করবে? Form update types, immutable data, permissions map, configuration এবং DTO/type transformation-এ।

## 4. Conditional Types — Condition অনুযায়ী Type

JavaScript-এ condition লিখি এভাবে:

```
const message = isLoggedIn ? "Welcome" : "Please login";
```

TypeScript-এর Conditional Type-এ `extends`, `?` এবং `:` দিয়ে type-level condition লেখা হয়।

### 4.1 Basic syntax

```
type IsString<T> = T extends string ? true : false;
```

ব্যবহার:

```
type A = IsString<string>; // true
type B = IsString<number>; // false
type C = IsString<"hello">; // true
```

এখানে `T extends string` পরীক্ষা করছে, `T` string-এর সঙ্গে assignable কি না।

### 4.2 Type অনুযায়ী আলাদা return type

```
type ResponseType<T> =
  T extends string ? { message: T } :
  T extends number ? { count: T } :
  { value: T };

type StringResponse = ResponseType<"Success">;
type NumberResponse = ResponseType<100>;
type BooleanResponse = ResponseType<boolean>;
```

ফলাফল:

```
type StringResponse = { message: "Success" };
type NumberResponse = { count: 100 };
type BooleanResponse = { value: boolean };
```

### 4.3 Conditional Type দিয়ে `Exclude` বোঝা

`Exclude<T, U>` হলো TypeScript-এর built-in utility, যা union type থেকে `U`-এর সঙ্গে assignable member বাদ দেয়।

এর সহজ implementation:

```
type MyExclude<T, U> = T extends U ? never : T;

type Status = "pending" | "success" | "failed";

type FinalStatus = MyExclude<Status, "pending">;
```

ফলাফল:

```
type FinalStatus = "success" | "failed";
```

এখানে `T` union-এর প্রতিটি member হিসেবে পরীক্ষা হয়। `"pending"`-এর জন্য result `never`; অন্য member-গুলো থেকে যায়।

### 4.4 Distributive Conditional Types

Conditional Type-এ `T` যখন naked type parameter হয়, তখন union-এর প্রতিটি member-এর ওপর আলাদাভাবে condition প্রয়োগ হয়।

```
type ToArray<T> = T extends unknown ? T[] : never;

type Result = ToArray<string | number>;
```

ফলাফল:

```
type Result = string[] | number[];
```

এটি `(string | number)[]`-এর সমান নয়।

দুটোর পার্থক্য:

```
type SeparateArrays = string[] | number[];
type MixedArray = (string | number)[];
```

- `SeparateArrays` — পুরো array হয় string-এর, নয় number-এর।
- `MixedArray` — একই array-তে string ও number দুটোই থাকতে পারে।

যদি union-কে একসঙ্গে পরীক্ষা করতে চাও, type parameter-কে tuple-এ wrap করতে পারো:

```
type ToArrayTogether<T> = [T] extends [unknown] ? T[] : never;

type Result = ToArrayTogether<string | number>;
// (string | number)[]
```

## 5. `infer` — Type-এর ভেতর থেকে Type বের করা

`infer` conditional type-এর ভেতরে কোনো অংশের type অনুমান করে একটি নতুন type variable হিসেবে ব্যবহার করতে দেয়।

এটিকে ভাবতে পারো: “এই structure-এর ভেতরে যে type আছে, সেটি বের করে দাও।”

### 5.1 Array-এর element type বের করা

```
type ElementType<T> =
  T extends (infer Item)[] ? Item : T;

type A = ElementType<string[]>; // string
type B = ElementType<number[]>; // number
type C = ElementType<boolean>;  // boolean
```

এখানে:

```
T extends (infer Item)[]
```

TypeScript পরীক্ষা করে `T` array কি না। Array হলে element type-টিকে `Item` হিসেবে infer করে।

### 5.2 Function-এর return type বের করা

```
type MyReturnType<T> =
  T extends (...args: never[]) => infer R ? R : never;

function getUserName() {
  return "Atiar";
}

function getUserId() {
  return 100;
}

type NameResult = MyReturnType<typeof getUserName>; // string
type IdResult = MyReturnType<typeof getUserId>;     // number
```

`infer R` function-এর return type বের করে `R` হিসেবে ধরে।

TypeScript-এ এই কাজের জন্য built-in `ReturnType<T>`-ও রয়েছে:

```
type NameResult = ReturnType<typeof getUserName>;
```

### 5.3 Promise-এর ভেতরের type বের করা

```
type UnwrapPromise<T> =
  T extends Promise<infer Value> ? Value : T;

type A = UnwrapPromise<Promise<string>>; // string
type B = UnwrapPromise<Promise<number>>; // number
```

Nested Promise-এর জন্য recursive version:

```
type DeepAwaited<T> =
  T extends Promise<infer Value> ? DeepAwaited<Value> : T;

type Result = DeepAwaited<Promise<Promise<number>>>;
// number
```

TypeScript-এর built-in `Awaited<T>`-ও Promise/thenable-এর resolved type বের করার জন্য ব্যবহার করা যায়।

### 5.4 Function parameter-এর type বের করা

```
type MyParameters<T> =
  T extends (...args: infer P) => unknown ? P : never;

function createUser(name: string, age: number) {
  return { name, age };
}

type CreateUserParams = MyParameters<typeof createUser>;
// [name: string, age: number]
```

Built-in বিকল্প:

```
type CreateUserParams = Parameters<typeof createUser>;
```

কখন ব্যবহার করবে? Function wrappers, reusable API utilities, async function-এর return type এবং library-level type definitions তৈরি করতে।

## 6. Template Literal Types — String Pattern থেকে Type

JavaScript-এর template literal-এর মতো দেখতে হলেও TypeScript-এর Template Literal Types compile-time-এ string-এর সম্ভাব্য pattern নির্ধারণ করে।

### 6.1 String literal তৈরি

```
type Color = "red" | "green" | "blue";

type ColorMessage = `Selected color: ${Color}`;
```

`ColorMessage` হবে:

```
type ColorMessage =
  | "Selected color: red"
  | "Selected color: green"
  | "Selected color: blue";
```

```
const message: ColorMessage = "Selected color: red";

// Error
// const invalid: ColorMessage = "Selected color: yellow";
```

### 6.2 Multiple union-এর combination

```
type Size = "small" | "large";
type Color = "red" | "blue";

type ProductVariant = `${Size}-${Color}`;
```

ফলাফল:

```
type ProductVariant =
  | "small-red"
  | "small-blue"
  | "large-red"
  | "large-blue";
```

প্রতিটি union-এর সম্ভাব্য combination তৈরি হয়।

### 6.3 Event name তৈরি

ধরো, একটি component-এ বিভিন্ন event-এর জন্য callback রাখতে চাও।

```
type EventName = "click" | "focus" | "blur";

type HandlerName = `on${Capitalize<EventName>}`;
```

ফলাফল:

```
type HandlerName = "onClick" | "onFocus" | "onBlur";
```

`Capitalize<T>` হলো TypeScript-এর built-in string utility type।

আরও কিছু built-in utility:

```
type A = Uppercase<"hello">;     // "HELLO"
type B = Lowercase<"HELLO">;     // "hello"
type C = Capitalize<"typescript">; // "Typescript"
type D = Uncapitalize<"Hello">;  // "hello"
```

### 6.4 Type-safe API route তৈরি

```
type Resource = "users" | "products" | "orders";

type ApiRoute = `/api/${Resource}`;

const userRoute: ApiRoute = "/api/users";
const productRoute: ApiRoute = "/api/products";

// Error
// const invalidRoute: ApiRoute = "/api/payments";
```

এটি ছোট application-এ route naming-এর ভুল কমাতে সাহায্য করতে পারে। তবে এটি runtime-এ route সত্যিই আছে কি না, তা যাচাই করে না।

### 6.5 Object property-এর জন্য event type

আগের `User` type ব্যবহার করি:

```
type User = {
  name: string;
  email: string;
};

type ChangeEventName<T> = `${string & keyof T}Changed`;

type UserEvent = ChangeEventName<User>;
```

এখন:

```
type UserEvent = "nameChanged" | "emailChanged";
```

আরও উন্নতভাবে, কোন property পরিবর্তিত হয়েছে তার সঙ্গে সেই property-এর type-ও যুক্ত করা যায়:

```
type Watchable<T> = {
  on<K extends string & keyof T>(
    eventName: `${K}Changed`,
    callback: (value: T[K]) => void
  ): void;
};
```

ব্যবহার:

```
declare const userWatcher: Watchable<User>;

userWatcher.on("nameChanged", (value) => {
  value.toUpperCase(); // value: string
});

userWatcher.on("emailChanged", (value) => {
  value.toLowerCase(); // value: string
});

// Error: এই event নেই
// userWatcher.on("ageChanged", () => {});
```

এখানে তিনটি feature একসঙ্গে কাজ করছে:

- `keyof T` — বৈধ property names।
- `` `${K}Changed` `` — event name-এর string pattern।
- `T[K]` — সংশ্লিষ্ট property-এর type।

এই ধরনের pattern reusable libraries এবং strongly typed event systems তৈরিতে কাজে লাগে।

## 7. Practical Project — Type-Safe API Utility System

এখন সবগুলো বিষয় দিয়ে একটি ছোট project বানাই।

### Folder structure

```
src/
├── types.ts
├── utilities.ts
└── main.ts
```

### Step 1 — `src/types.ts`

```
export const ORDER_STATUS = {
  PENDING: "pending",
  PROCESSING: "processing",
  COMPLETED: "completed",
} as const;

export type OrderStatus =
  (typeof ORDER_STATUS)[keyof typeof ORDER_STATUS];

export type Order = {
  id: number;
  customerName: string;
  total: number;
  status: OrderStatus;
};

export type ApiResponse<T> = {
  success: boolean;
  data: T;
};

export type OrderUpdate = Partial<
  Pick<Order, "status" | "total">
>;

export type OrderField = keyof Order;

export type OrderFieldValue = Order[OrderField];

export type ApiRoute = `/api/${"orders" | "users"}`;
```

এখানে:

- `typeof` ও `keyof` দিয়ে `OrderStatus` তৈরি হয়েছে।
- `Partial` ও `Pick` দিয়ে update type তৈরি হয়েছে।
- `Order[OrderField]` দিয়ে property values-এর union type তৈরি হয়েছে।
- Template Literal Type দিয়ে API route-এর pattern তৈরি হয়েছে।

### Step 2 — `src/utilities.ts`

```
import type { Order } from "./types";

export function getById<T extends { id: number }>(
  items: readonly T[],
  id: number
): T | undefined {
  return items.find((item) => item.id === id);
}

export function getProperty<T, K extends keyof T>(
  object: T,
  key: K
): T[K] {
  return object[key];
}

export type UnwrapArray<T> =
  T extends (infer Item)[] ? Item : T;

export type UnwrapPromise<T> =
  T extends Promise<infer Value> ? Value : T;

export function updateOrder(
  order: Order,
  update: Partial<Pick<Order, "status" | "total">>
): Order {
  return {
    ...order,
    ...update,
  };
}
```

`updateOrder()` একটি নতুন object return করছে, তাই মূল object সরাসরি পরিবর্তিত হচ্ছে না।

### Step 3 — `src/main.ts`

```
import {
  ORDER_STATUS,
  type Order,
  type ApiResponse,
  type OrderUpdate,
  type ApiRoute,
} from "./types";

import {
  getById,
  getProperty,
  updateOrder,
} from "./utilities";

const orders: Order[] = [
  {
    id: 1,
    customerName: "Atiar",
    total: 2500,
    status: ORDER_STATUS.PENDING,
  },
  {
    id: 2,
    customerName: "Rahim",
    total: 1800,
    status: ORDER_STATUS.COMPLETED,
  },
];

const response: ApiResponse<Order[]> = {
  success: true,
  data: orders,
};

const order = getById(response.data, 1);

if (order) {
  console.log("Customer:", getProperty(order, "customerName"));

  const changes: OrderUpdate = {
    status: ORDER_STATUS.PROCESSING,
    total: 2700,
  };

  const updatedOrder = updateOrder(order, changes);

  console.log("Updated order:", updatedOrder);
}

const route: ApiRoute = "/api/orders";

console.log("Route:", route);
```

### Step 4 — Run

আগের TypeScript course project-এ `dev` script থাকলে:

```
npm run dev
```

অথবা:

```
npm run build
npm start
```

Expected output-এর মূল অংশ:

```
Customer: Atiar
Updated order: {
  id: 1,
  customerName: 'Atiar',
  total: 2700,
  status: 'processing'
}
Route: /api/orders
```

এটি একটি type-level learning project, production API client নয়। বাস্তব API থেকে আসা JSON-এর structure runtime-এ যাচাই করার জন্য Zod-এর মতো schema validation library বা নিজস্ব validation ব্যবহার করতে হবে। TypeScript-এর type declaration একাই incoming data validate করে না।

## 8. কখন কোন Advanced Type ব্যবহার করবে?

| Feature                | ব্যবহার                        | বাস্তব উদাহরণ                 |
| ---------------------- | ------------------------------ | ----------------------------- |
| `typeof`               | Value থেকে type নেওয়া          | `type Config = typeof config` |
| Indexed access         | Property-এর type বের করা       | `User["email"]`               |
| Mapped types           | Existing type transform করা    | `Partial<User>`               |
| Conditional types      | Condition অনুযায়ী type তৈরি    | `T extends string ? A : B`    |
| `infer`                | Type-এর ভেতর থেকে type বের করা | `ReturnType<T>`               |
| Template literal types | String pattern তৈরি            | `` `/api/${Resource}` ``      |

## 9. Practice Tasks

নিজে code লিখে সমাধান করো। প্রতিটি task-এ `npm run typecheck` চালিয়ে type error পরীক্ষা করবে।

## M01.13 Practice

0/7

Task 1 — typeof

একটি CONFIG object তৈরি করো। typeof দিয়ে Config type বের করে আরেকটি valid configuration object বানাও।

Task 2 — Indexed access

Product type থেকে Product['price'] এবং Product['name' | 'price'] type তৈরি করো।

Task 3 — Mapped types

MyPartial\<T> ও MyReadonly\<T> implement করো।

Task 4 — Conditional types

IsArray\<T> তৈরি করো, যা array type-এর জন্য true এবং অন্য type-এর জন্য false return করবে।

Task 5 — infer

একটি function-এর return type এবং Promise-এর resolved type extract করো।

Task 6 — Template literals

'get' | 'create' | 'delete' এবং 'user' | 'product' দিয়ে operation-name union তৈরি করো।

Task 7 — Mini project

Order type, status union, Partial update type এবং getProperty\<T, K> দিয়ে order management utility তৈরি করো।

## 10. Quick Quiz

1\. \`typeof config\` type position-এ কী করে?

Object-কে runtime-এ convert করে

config-এর inferred type নেয়

সব property optional করে

2\. \`Product['price']\` কী?

price-এর value

price property-এর type

পুরো Product object

3\. Mapped type-এ \`[K in keyof T]\` কী বোঝায়?

T-এর key-গুলোর ওপর iterate করা

শুধু একটি key তৈরি করা

সব key delete করা

4\. \`T extends string ? A : B\` কী?

Generic function

Conditional type

Template literal type

5\. \`infer R\` সাধারণত কী কাজে লাগে?

Runtime error ধরতে

Type structure-এর ভেতর থেকে type extract করতে

Object freeze করতে

6\. \`\` type Route = \`/api/${'users' | 'orders'}\` \`\` কী তৈরি করে?

যেকোনো string

দুটি নির্দিষ্ট route-এর union

শুধু একটি runtime URL

Check answers

## 11. পরের লেসন

M01.14 — TypeScript Classes, OOP & Advanced Object Types

পরের লেসনে শিখব:

- Classes, constructors এবং access modifiers
- `public`, `private`, `protected`, `readonly`
- `implements` ও `abstract` classes
- Inheritance এবং composition
- Static properties/methods
- `this` typing
- Class-based design বনাম plain objects
- বাস্তব Product/Order service-এর type-safe implementation

এই লেসন শেষে তোমার লক্ষ্য হবে শুধু type লেখা নয়, বরং বড় TypeScript application-এর structure ও reusable type design বুঝতে পারা।

---
# M01.14 — TypeScript Classes, OOP & Advanced Object Types

এই লেসনে আমরা TypeScript-এর Object-Oriented Programming (OOP) শিখব—একদম basic থেকে বাস্তব project পর্যন্ত। বিশেষভাবে দেখব কীভাবে `Product` ও `Order`-এর মতো entity নিয়ে reusable, type-safe service তৈরি করা যায়।

তুমি যেহেতু React, Next.js এবং backend development-এর জন্য TypeScript শিখছ, তাই উদাহরণগুলো ecommerce application-এর ভিত্তিতে সাজানো হয়েছে।

## আজকের শেখার বিষয়

Part 1 — Classes & Constructors

Class, object, constructor, properties ও methods

Part 2 — Access Modifiers

public, private, protected, readonly

Part 3 — OOP Design

Interfaces, implements, abstract classes, inheritance ও composition

Part 4 — Advanced TypeScript

Static members, this typing, type-safe Product/Order services

## 1. Class, Object, Property ও Method

প্রথমে একটি সাধারণ উদাহরণ দেখি।

```
class User {
  name: string;
  age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  introduce(): string {
    return `My name is ${this.name}, age ${this.age}`;
  }
}

const user1 = new User("Atiar", 25);
const user2 = new User("Rahim", 30);

console.log(user1.introduce());
console.log(user2.introduce());
```

Output:

```
My name is Atiar, age 25
My name is Rahim, age 30
```

এবার প্রতিটি অংশ বুঝি।

- `class User` — object তৈরির জন্য একটি class declaration।
- `name: string` — property এবং তার type।
- `constructor()` — `new User(...)` দিয়ে object তৈরি হলে যে initialization logic চলে।
- `this.name` — বর্তমান instance-এর `name` property।
- `introduce()` — class-এর method।
- `new User(...)` — নতুন instance তৈরি করে।

একটি class থেকে অনেকগুলো object তৈরি করা যায়। প্রতিটি instance-এর নিজস্ব `name` ও `age` থাকবে।

### Class বনাম Object

Class = কাঠামো ও আচরণের সংজ্ঞা

কোন properties থাকবে এবং কী methods কাজ করবে, তা নির্ধারণ করে।

Object = তৈরি করা instance

যেমন `user1` এবং `user2`, যারা একই class থেকে তৈরি কিন্তু আলাদা data ধারণ করে।

## 2. Constructor এবং Parameter Properties

TypeScript-এ constructor লেখার দুটি প্রচলিত পদ্ধতি আছে।

### পদ্ধতি A — আলাদা property declaration

```
class Product {
  id: number;
  name: string;
  price: number;

  constructor(id: number, name: string, price: number) {
    this.id = id;
    this.name = name;
    this.price = price;
  }
}
```

### পদ্ধতি B — Parameter properties

```
class Product {
  constructor(
    public id: number,
    public name: string,
    public price: number
  ) {}
}

const product = new Product(1, "Keyboard", 1200);

console.log(product.name);
```

দ্বিতীয় পদ্ধতিতে `public` লিখলে TypeScript constructor parameter থেকে property-ও তৈরি করে। এটি শুধু সংক্ষিপ্ত syntax—constructor-এর ভিতরে property assignment আলাদা করে লিখতে হয় না।

### Constructor validation

```
class Product {
  constructor(
    public readonly id: number,
    public name: string,
    public price: number
  ) {
    if (price < 0) {
      throw new Error("Price cannot be negative");
    }
  }
}

const keyboard = new Product(1, "Keyboard", 1200);
```

এখানে negative price হলে object তৈরি করা হবে না, কারণ constructor error throw করছে।

মনে রাখবে, TypeScript-এর `number` type নিজে থেকে price positive কি না যাচাই করে না। Business rules প্রয়োজন হলে runtime validation লিখতে হবে।

## 3. Access Modifiers — `public`, `private`, `protected`, `readonly`

Access modifiers দিয়ে class-এর property বা method কোথা থেকে ব্যবহার করা যাবে, তা নিয়ন্ত্রণ করা হয়।

### 3.1 `public`

`public` property class-এর বাইরে থেকেও ব্যবহার করা যায়। এটি default access level।

```
class Product {
  constructor(
    public name: string,
    public price: number
  ) {}
}

const product = new Product("Mouse", 500);

console.log(product.name); // Mouse

product.price = 600;
console.log(product.price); // 600
```

`public` স্পষ্ট করে লিখতে পারো, আবার বাদও দিতে পারো।

### 3.2 `private`

`private` property সাধারণত শুধু সেই class-এর ভিতরে ব্যবহার করা যায়।

```
class BankAccount {
  private balance: number;

  constructor(initialBalance: number) {
    this.balance = initialBalance;
  }

  deposit(amount: number): void {
    if (amount <= 0) {
      throw new Error("Amount must be positive");
    }

    this.balance += amount;
  }

  getBalance(): number {
    return this.balance;
  }
}

const account = new BankAccount(1000);

account.deposit(500);

console.log(account.getBalance()); // 1500

// account.balance; // Error: private property
```

এখানে বাইরের code সরাসরি balance পরিবর্তন করতে পারে না। পরিবর্তে `deposit()`-এর মতো method দিয়ে নির্দিষ্ট নিয়মে পরিবর্তন করা হয়।

গুরুত্বপূর্ণ: TypeScript-এর `private` মূলত compile-time restriction। এটি runtime-এ সব পরিস্থিতিতে JavaScript property-কে গোপন করে না। সত্যিকারের JavaScript runtime private field দরকার হলে `#balance` ব্যবহার করা যায়।

```
class SecureAccount {
  #balance = 1000;

  getBalance(): number {
    return this.#balance;
  }
}
```

`#balance` হলো JavaScript-এর native private field।

### 3.3 `protected`

`protected` property class-এর ভিতরে এবং subclass-এর ভিতরে ব্যবহার করা যায়, কিন্তু সাধারণত class-এর বাইরের code থেকে নয়।

```
class Employee {
  constructor(
    protected name: string
  ) {}

  describe(): string {
    return `Employee: ${this.name}`;
  }
}

class Manager extends Employee {
  getManagerName(): string {
    return this.name;
  }
}

const manager = new Manager("Atiar");

console.log(manager.getManagerName()); // Atiar

// manager.name; // Error
```

`Manager` হলো `Employee`-এর subclass, তাই সে inherited `protected name` ব্যবহার করতে পারে।

### 3.4 `readonly`

`readonly` property initialize হওয়ার পরে সাধারণত পুনরায় assign করা যায় না।

```
class Product {
  constructor(
    public readonly id: number,
    public name: string
  ) {}
}

const product = new Product(1, "Mouse");

console.log(product.id);

// product.id = 2; // Error
product.name = "Gaming Mouse"; // Valid
```

এখানে `id` পরিবর্তন করা যাবে না, কিন্তু `name` পরিবর্তন করা যাবে।

মনে রাখবে:

- `readonly` — assignment restriction।
- `private` — access restriction।
- `protected` — class এবং subclass-এর access।
- `public` — সাধারণ public access।

`readonly` কোনো nested object-কে স্বয়ংক্রিয়ভাবে deep-freeze করে না।

## 4. Interface এবং `implements`

Interface class কী কী property ও method সরবরাহ করবে তার contract নির্ধারণ করতে পারে।

```
interface PaymentMethod {
  pay(amount: number): boolean;
}
```

এখন কোনো class `PaymentMethod` implement করলে তাকে `pay()` method দিতে হবে।

```
class CardPayment implements PaymentMethod {
  pay(amount: number): boolean {
    console.log(`Paid ৳${amount} using card`);
    return true;
  }
}

class CashPayment implements PaymentMethod {
  pay(amount: number): boolean {
    console.log(`Paid ৳${amount} using cash`);
    return true;
  }
}

const card = new CardPayment();
card.pay(1200);

const cash = new CashPayment();
cash.pay(500);
```

একই interface ভিন্ন class-এর জন্য একই contract নিশ্চিত করছে।

### কেন এটি গুরুত্বপূর্ণ?

ধরো, তোমার ecommerce application-এ Card, Cash ও Mobile Banking payment আছে। প্রতিটি payment method-এর internal implementation আলাদা হতে পারে, কিন্তু তাদের সবার `pay(amount)` method থাকবে।

এতে calling code নির্দিষ্ট class-এর implementation-এর ওপর কম নির্ভরশীল হয়।

```
function checkout(
  paymentMethod: PaymentMethod,
  amount: number
): boolean {
  return paymentMethod.pay(amount);
}

checkout(new CardPayment(), 1200);
checkout(new CashPayment(), 500);
```

`checkout()` জানে না payment card দিয়ে হচ্ছে নাকি cash দিয়ে। এটি শুধু interface-এর contract ব্যবহার করে।

এটাই polymorphism-এর একটি practical উদাহরণ।

## 5. Abstract Classes

`abstract class` এমন একটি base class, যার কিছু behaviour সাধারণভাবে implement করা থাকতে পারে এবং কিছু behaviour subclass-কে implement করতে হয়।

```
abstract class PaymentProcessor {
  constructor(
    protected currency: string
  ) {}

  formatAmount(amount: number): string {
    return `${this.currency}${amount}`;
  }

  abstract pay(amount: number): boolean;
}
```

এখানে:

- `formatAmount()`-এর implementation দেওয়া আছে।
- `pay()` শুধু declare করা হয়েছে; subclass-কে implementation দিতে হবে।

```
class BkashPayment extends PaymentProcessor {
  constructor() {
    super("৳");
  }

  pay(amount: number): boolean {
    console.log(
      `Processing bKash payment: ${this.formatAmount(amount)}`
    );

    return true;
  }
}

const payment = new BkashPayment();

payment.pay(1500);

// Error: abstract class সরাসরি instantiate করা যায় না
// const processor = new PaymentProcessor("৳");
```

### `interface` বনাম `abstract class`

| বিষয়                           | Interface                                 | Abstract class                           |
| ------------------------------ | ----------------------------------------- | ---------------------------------------- |
| Contract নির্ধারণ              | হ্যাঁ                                     | হ্যাঁ                                    |
| Concrete method implementation | না                                        | হ্যাঁ                                    |
| Constructor/instance state     | নিজস্ব runtime constructor নেই            | আছে                                      |
| `extends`                      | interface অন্য interface extend করতে পারে | class abstract class extend করতে পারে    |
| `implements`                   | class interface implement করে             | concrete class abstract class extend করে |

সহজ নিয়ম:

- শুধু contract দরকার হলে `interface`।
- Shared state ও reusable implementation দরকার হলে `abstract class` বিবেচনা করো।

## 6. Inheritance — `extends`

Inheritance দিয়ে একটি class অন্য class-এর properties ও methods inherit করতে পারে।

```
class Product {
  constructor(
    public id: number,
    public name: string,
    public price: number
  ) {}

  getPrice(): number {
    return this.price;
  }
}

class DiscountedProduct extends Product {
  constructor(
    id: number,
    name: string,
    price: number,
    public discountPercent: number
  ) {
    super(id, name, price);
  }

  getDiscountedPrice(): number {
    return this.price * (1 - this.discountPercent / 100);
  }
}

const product = new DiscountedProduct(
  1,
  "Keyboard",
  2000,
  10
);

console.log(product.getPrice());           // 2000
console.log(product.getDiscountedPrice()); // 1800
```

### এখানে কী হচ্ছে?

- `DiscountedProduct extends Product` — inheritance।
- `super(...)` — parent class-এর constructor call।
- `getPrice()` — parent class থেকে পাওয়া method।
- `getDiscountedPrice()` — child class-এর নিজস্ব method।

যখন child class নিজস্ব constructor সংজ্ঞায়িত করে, তখন parent class-এর initialization-এর জন্য `super(...)` call করতে হয়, এবং `this` ব্যবহার করার আগে সেটি করতে হবে।

### Method overriding

Subclass parent-এর method-এর implementation পরিবর্তন করতে পারে।

```
class Product {
  constructor(public name: string) {}

  getLabel(): string {
    return this.name;
  }
}

class FeaturedProduct extends Product {
  override getLabel(): string {
    return `⭐ ${this.name}`;
  }
}
```

`override` keyword বোঝায়, তুমি ইচ্ছাকৃতভাবে parent-এর method override করছ। উপযুক্ত TypeScript configuration-এ ভুল method name বা override mismatch ধরতে এটি সাহায্য করে।

## 7. Composition — Object-এর মধ্যে অন্য Object ব্যবহার

Inheritance সব সমস্যার সেরা সমাধান নয়। অনেক ক্ষেত্রে একটি class-কে অন্য class-এর behaviour ব্যবহার করতে দেওয়া ভালো।

ধরো, একটি `OrderService` order তৈরি করবে এবং payment processor দিয়ে payment করবে।

```
interface PaymentProcessor {
  pay(amount: number): boolean;
}

class SimplePayment implements PaymentProcessor {
  pay(amount: number): boolean {
    console.log(`Payment received: ৳${amount}`);
    return true;
  }
}

class OrderService {
  constructor(
    private paymentProcessor: PaymentProcessor
  ) {}

  checkout(total: number): boolean {
    return this.paymentProcessor.pay(total);
  }
}

const paymentProcessor = new SimplePayment();
const orderService = new OrderService(paymentProcessor);

orderService.checkout(2500);
```

`OrderService` নিজে payment process implement করছে না। এটি একটি `PaymentProcessor` object ব্যবহার করছে।

এটাই composition-এর একটি উদাহরণ।

### Inheritance বনাম Composition

Inheritance — “is-a” সম্পর্ক

`DiscountedProduct` হলো এক ধরনের `Product`।

Composition — “has-a / uses-a” সম্পর্ক

`OrderService` একটি `PaymentProcessor` ব্যবহার করে।

বাস্তব application-এ composition ব্যবহার করলে dependency বদলানো ও unit testing অনেক সময় সহজ হয়। তবে inheritance-ও সঠিক সম্পর্কের ক্ষেত্রে উপকারী।

## 8. Static Properties ও Methods

`static` member class-এর সঙ্গে যুক্ত থাকে, আলাদা instance-এর সঙ্গে নয়।

```
class MathHelper {
  static readonly PI = 3.14159;

  static square(value: number): number {
    return value * value;
  }
}

console.log(MathHelper.PI);
console.log(MathHelper.square(5)); // 25
```

এখানে `new MathHelper()` তৈরি না করেই `MathHelper.square(5)` call করা যায়।

### Static counter

```
class Product {
  private static nextId = 1;

  readonly id: number;

  constructor(public name: string) {
    this.id = Product.nextId++;
  }
}

const p1 = new Product("Mouse");
const p2 = new Product("Keyboard");

console.log(p1.id); // 1
console.log(p2.id); // 2
```

এখানে `nextId` সব instance-এর মধ্যে shared।

তবে এটি শুধু demonstration। বাস্তব database application-এ এই ধরনের counter দিয়ে globally unique ID তৈরি করা নিরাপদ নয়—একাধিক process বা server থাকলে সংঘর্ষ হতে পারে। Database-generated ID বা UUID ব্যবহার করো।

### Static বনাম instance members

| Member            | ব্যবহার                              |
| ----------------- | ------------------------------------ |
| Instance property | প্রতিটি object-এর নিজস্ব data        |
| Instance method   | নির্দিষ্ট object-এর data নিয়ে কাজ    |
| Static property   | Class-এর সঙ্গে shared data           |
| Static method     | Instance ছাড়াই class-level operation |

`static` method-এ সাধারণ instance-এর `this.name` পাওয়া যায় না, কারণ এটি কোনো নির্দিষ্ট instance-এর method নয়।

## 9. `this` Typing

JavaScript-এ `this`-এর value নির্ভর করতে পারে function কীভাবে call করা হচ্ছে তার ওপর। TypeScript-এ `this` parameter ব্যবহার করে প্রত্যাশিত calling context নির্দিষ্ট করা যায়।

### 9.1 `this` context নির্দিষ্ট করা

```
type ClickHandler = (this: HTMLButtonElement, event: MouseEvent) => void;
```

এটি বোঝায়, এই function type-এর `this` context হবে `HTMLButtonElement`।

TypeScript-এর `this` parameter একটি compile-time annotation; এটি JavaScript output-এ সাধারণ function argument হিসেবে থাকে না।

### 9.2 Method chain-এর জন্য `this`

```
class Counter {
  private count = 0;

  increment(): this {
    this.count++;
    return this;
  }

  decrement(): this {
    this.count--;
    return this;
  }

  getValue(): number {
    return this.count;
  }
}

const counter = new Counter();

const value = counter
  .increment()
  .increment()
  .decrement()
  .getValue();

console.log(value); // 1
```

`increment(): this` মানে method-টি বর্তমান instance type-টাই return করবে। এতে chaining করা যায় এবং subclass-এর ক্ষেত্রেও fluent API তৈরি করা সহজ হয়।

### 9.3 `this` হারিয়ে যাওয়ার সমস্যা

```
class Greeter {
  constructor(private name: string) {}

  greet = (): string => {
    return `Hello, ${this.name}`;
  };
}

const greeter = new Greeter("Atiar");
const greet = greeter.greet;

console.log(greet()); // Hello, Atiar
```

Arrow function class field-এর initializer হিসেবে ব্যবহৃত হওয়ায় এটি instance-এর `this` ধরে রাখে। তবে প্রতিটি instance-এর জন্য আলাদা function তৈরি হয়।

সাধারণ method-ও ব্যবহার করা যায়, কিন্তু সেটিকে callback হিসেবে আলাদা করে পাঠানোর সময় `this` binding-এর দিকে খেয়াল রাখতে হবে।

## 10. Class-based Design বনাম Plain Objects

TypeScript-এ সবকিছু class দিয়ে তৈরি করার দরকার নেই। অনেক সময় plain object এবং function দিয়েই সহজ, পরিষ্কার design পাওয়া যায়।

### Plain object approach

```
type Product = {
  id: number;
  name: string;
  price: number;
};

function calculateDiscount(
  product: Product,
  discountPercent: number
): number {
  return product.price * (1 - discountPercent / 100);
}

const product: Product = {
  id: 1,
  name: "Mouse",
  price: 500,
};

console.log(calculateDiscount(product, 10)); // 450
```

### Class-based approach

```
class Product {
  constructor(
    public readonly id: number,
    public name: string,
    public price: number
  ) {}

  calculateDiscount(discountPercent: number): number {
    return this.price * (1 - discountPercent / 100);
  }
}

const product = new Product(1, "Mouse", 500);

console.log(product.calculateDiscount(10)); // 450
```

দুটি পদ্ধতিই valid। কোনটি ব্যবহার করবে, তা data model ও business logic-এর প্রয়োজনের ওপর নির্ভর করে।

| পরিস্থিতি                            | উপযোগী পদ্ধতি                             |
| ------------------------------------ | ----------------------------------------- |
| API response, DTO বা React props     | Plain object + `type`/`interface`         |
| Simple transformations               | Functions                                 |
| Instance state ও lifecycle দরকার     | Class                                     |
| Shared implementation ও polymorphism | Class + interface                         |
| React component state                | সাধারণত function component + hooks        |
| Backend business service             | Plain functions অথবা class—design অনুযায়ী |

React/Next.js-এর জন্য: component বা API data-এর প্রতিটি object-কে class বানানোর প্রয়োজন নেই। সাধারণত `type`/`interface`, function এবং React hooks বেশি সরল। Class ব্যবহার করো যখন তা সত্যিই shared state, behaviour বা dependency management সহজ করে।

## 11. Real Project — Type-Safe Product & Order Service

এখন একটি ছোট ecommerce domain তৈরি করি। এখানে থাকবে:

- `Product` এবং `Order` type
- Product inventory service
- Order service
- Payment interface
- Class composition
- Runtime validation
- Immutable order update

### Folder structure

```
src/
├── types/
│   └── ecommerce.ts
├── services/
│   ├── ProductService.ts
│   └── OrderService.ts
└── main.ts
```

### Step 1 — `src/types/ecommerce.ts`

```
export type Product = {
  readonly id: number;
  name: string;
  price: number;
  stock: number;
};

export type OrderStatus =
  | "pending"
  | "paid"
  | "cancelled";

export type Order = {
  readonly id: number;
  readonly productId: number;
  quantity: number;
  total: number;
  status: OrderStatus;
};

export interface PaymentProcessor {
  pay(amount: number): boolean;
}
```

এখানে `id` এবং `productId` read-only। `OrderStatus` union type হওয়ায় ইচ্ছামতো status লেখা যাবে না।

### Step 2 — `src/services/ProductService.ts`

```
import type { Product } from "../types/ecommerce";

export class ProductService {
  private products: Product[] = [];

  addProduct(product: Product): void {
    if (product.price < 0) {
      throw new Error("Price cannot be negative");
    }

    if (!Number.isInteger(product.stock) || product.stock < 0) {
      throw new Error("Stock must be a non-negative integer");
    }

    if (this.products.some((item) => item.id === product.id)) {
      throw new Error("Product ID already exists");
    }

    this.products.push({ ...product });
  }

  getById(id: number): Product | undefined {
    const product = this.products.find((item) => item.id === id);

    return product ? { ...product } : undefined;
  }

  listProducts(): Product[] {
    return this.products.map((product) => ({ ...product }));
  }

  reduceStock(id: number, quantity: number): void {
    if (!Number.isInteger(quantity) || quantity <= 0) {
      throw new Error("Quantity must be a positive integer");
    }

    const product = this.products.find((item) => item.id === id);

    if (!product) {
      throw new Error("Product not found");
    }

    if (product.stock < quantity) {
      throw new Error("Insufficient stock");
    }

    product.stock -= quantity;
  }
}
```

এখানে একটি গুরুত্বপূর্ণ design decision: `getById()` এবং `listProducts()` copy return করছে, যাতে caller-এর হাতে internal array বা stored object-এর সরাসরি reference না যায়। এতে accidental mutation-এর ঝুঁকি কমে।

তবে এটি shallow copy; ভবিষ্যতে nested object যোগ করলে nested structure-এর জন্য আলাদা protection প্রয়োজন হতে পারে।

### Step 3 — `src/services/OrderService.ts`

```
import type {
  Order,
  PaymentProcessor,
} from "../types/ecommerce";

import { ProductService } from "./ProductService";

export class OrderService {
  private static nextOrderId = 1;

  private orders: Order[] = [];

  constructor(
    private productService: ProductService,
    private paymentProcessor: PaymentProcessor
  ) {}

  createOrder(productId: number, quantity: number): Order {
    if (!Number.isInteger(quantity) || quantity <= 0) {
      throw new Error("Quantity must be a positive integer");
    }

    const product = this.productService.getById(productId);

    if (!product) {
      throw new Error("Product not found");
    }

    if (product.stock < quantity) {
      throw new Error("Insufficient stock");
    }

    const total = product.price * quantity;

    this.productService.reduceStock(productId, quantity);

    const order: Order = {
      id: OrderService.nextOrderId++,
      productId,
      quantity,
      total,
      status: "pending",
    };

    this.orders.push(order);

    return { ...order };
  }

  payOrder(orderId: number): Order {
    const order = this.orders.find((item) => item.id === orderId);

    if (!order) {
      throw new Error("Order not found");
    }

    if (order.status !== "pending") {
      throw new Error("Only pending orders can be paid");
    }

    const paid = this.paymentProcessor.pay(order.total);

    if (!paid) {
      throw new Error("Payment failed");
    }

    order.status = "paid";

    return { ...order };
  }

  getOrder(orderId: number): Order | undefined {
    const order = this.orders.find((item) => item.id === orderId);

    return order ? { ...order } : undefined;
  }
}
```

এখানে `OrderService` নিজে payment provider-এর implementation জানে না। এটি `PaymentProcessor` interface-এর ওপর নির্ভর করছে।

এছাড়া `static nextOrderId` দিয়ে order ID তৈরি করা হয়েছে শুধু শেখার সুবিধার জন্য। Production application-এ database ID বা UUID ব্যবহার করা উচিত।

### Step 4 — `src/main.ts`

```
import { ProductService } from "./services/ProductService";
import { OrderService } from "./services/OrderService";

import type {
  PaymentProcessor,
} from "./types/ecommerce";

class DemoPayment implements PaymentProcessor {
  pay(amount: number): boolean {
    console.log(`Demo payment: ৳${amount}`);
    return true;
  }
}

const productService = new ProductService();

productService.addProduct({
  id: 1,
  name: "Keyboard",
  price: 1200,
  stock: 10,
});

productService.addProduct({
  id: 2,
  name: "Mouse",
  price: 500,
  stock: 20,
});

const paymentProcessor = new DemoPayment();

const orderService = new OrderService(
  productService,
  paymentProcessor
);

const order = orderService.createOrder(1, 2);

console.log("Created order:", order);

const paidOrder = orderService.payOrder(order.id);

console.log("Paid order:", paidOrder);
console.log("Remaining stock:", productService.getById(1)?.stock);
```

Expected output-এর মূল অংশ:

```
Created order: {
  id: 1,
  productId: 1,
  quantity: 2,
  total: 2400,
  status: 'pending'
}
Demo payment: ৳2400
Paid order: {
  id: 1,
  productId: 1,
  quantity: 2,
  total: 2400,
  status: 'paid'
}
Remaining stock: 8
```

### এই project-এ কোন OOP concept ব্যবহার হলো?

| Concept            | Code example                                                  |
| ------------------ | ------------------------------------------------------------- |
| Encapsulation      | `private products`, `private orders`                          |
| Interface          | `PaymentProcessor`                                            |
| Implements         | `DemoPayment implements PaymentProcessor`                     |
| Composition        | `OrderService`-এর মধ্যে `ProductService` ও payment dependency |
| Static member      | `OrderService.nextOrderId`                                    |
| Readonly           | Product ও Order-এর ID                                         |
| Runtime validation | Stock, quantity ও price checks                                |
| Union types        | `OrderStatus`                                                 |

### Production-এর জন্য কী কী আরও দরকার?

এই উদাহরণটি শেখার জন্য। বাস্তব ecommerce backend-এ আরও প্রয়োজন:

- Database persistence ও transaction
- Concurrent stock updates ঠেকানো
- Payment gateway-এর verified response/webhook
- Authentication ও authorization
- Error handling ও automated tests
- Database-generated IDs
- Money-এর জন্য উপযুক্ত decimal representation
- Order ও stock update একই database transaction-এ সম্পন্ন করা

এখানে `ProductService` এবং `OrderService` শুধু memory-তে data রাখছে। Application restart হলে data হারিয়ে যাবে। আর stock কমানোর পর payment ব্যর্থ হলে stock restore করার logic-ও এই demo-তে নেই।

## 12. Practice Tasks

## M01.14 Practice Checklist

0/7

Task 1 — Constructor

একটি Student class তৈরি করো, যেখানে id, name ও marks থাকবে। \`getResult()\` method দিয়ে marks 40 বা তার বেশি হলে pass return করো।

Task 2 — Access modifiers

BankAccount class-এ private balance, deposit(), withdraw() ও getBalance() তৈরি করো। Invalid amount reject করো।

Task 3 — Interface

EmailNotification ও SMSNotification class তৈরি করো। উভয় class-কে NotificationSender interface implement করতে হবে।

Task 4 — Abstract class

abstract Shape class তৈরি করো, যাতে abstract getArea() থাকবে। Circle ও Rectangle implement করো।

Task 5 — Composition

OrderService-এর মধ্যে PaymentProcessor dependency inject করো। CashPayment ও DemoPayment দিয়ে পরীক্ষা করো।

Task 6 — Static ও this

একটি Counter class তৈরি করো, যেখানে chainable increment(): this এবং decrement(): this থাকবে।

Task 7 — Ecommerce

ProductService ও OrderService extend করো: cancel order, stock restore এবং duplicate order checks যোগ করো।

## 13. Quick Quiz — OOP বুঝেছ কি না?

1\. Constructor কখন চলে?

প্রতিবার method call হলে

নতুন instance তৈরি হওয়ার সময়

শুধু class compile হওয়ার সময়

2\. \`private\` property-এর উদ্দেশ্য কী?

সব জায়গা থেকে access দেওয়া

Class-এর বাইরে direct access সীমিত করা

Property-কে readonly করা

3\. \`implements\` কী করে?

Interface-এর contract পূরণ হচ্ছে কি না যাচাই করে

একটি class থেকে object তৈরি করে

Parent constructor call করে

4\. Abstract class সম্পর্কে সঠিক কোনটি?

এটি সবসময় সরাসরি instantiate করা যায়

এতে abstract ও concrete method থাকতে পারে

এতে কোনো constructor থাকতে পারে না

5\. Composition-এর উদাহরণ কোনটি?

DiscountedProduct extends Product

OrderService একটি PaymentProcessor ব্যবহার করে

শুধু public property লেখা

6\. \`static\` method কীভাবে call করা হয়?

সাধারণত class name দিয়ে

শুধু constructor থেকে

শুধু subclass থেকে

7\. React API response-এর জন্য কোনটি সাধারণত উপযুক্ত?

প্রতিটি response-কে class বানানো বাধ্যতামূলক

Plain object type/interface

সব data any করা

উত্তর যাচাই করো

## 14. Final Revision

এই লেসনের সবচেয়ে গুরুত্বপূর্ণ ধারণাগুলো মনে রাখো:

- Class: data ও behaviour-এর structure।
- Constructor: instance initialize করে।
- Access modifiers: member-এর access সীমিত বা নির্ধারণ করে।
- Interface: contract নির্ধারণ করে।
- Abstract class: shared implementation ও বাধ্যতামূলক subclass behaviour নির্ধারণ করতে পারে।
- Inheritance: parent class-এর behaviour পুনর্ব্যবহার করে।
- Composition: অন্য object-কে dependency হিসেবে ব্যবহার করে।
- Static: instance নয়, class-এর সঙ্গে যুক্ত।
- `this` typing: method chaining ও calling context type-safe করতে সাহায্য করে।
- Plain objects: API data, DTO এবং React props-এর জন্য সাধারণত সহজ সমাধান।

পরবর্তী লেসন হবে M01.15 — TypeScript Modules, Imports, Exports & Project Architecture। সেখানে শিখব কীভাবে বড় TypeScript project-কে modules, reusable utilities, types, services এবং পরিষ্কার folder structure-এ ভাগ করতে হয়।

---
# M01.15 — TypeScript Modules, Imports, Exports & Project Architecture

এই লেসনে আমরা শিখব কীভাবে একটি বড় TypeScript project-কে ছোট ছোট, reusable এবং maintainable ফাইলে ভাগ করতে হয়। আগের লেসনে আমরা `ProductService`, `OrderService` এবং `PaymentProcessor` তৈরি করেছি। এবার এগুলোকে সঠিকভাবে আলাদা module-এ রাখব।

এই লেসনের লক্ষ্য: তুমি যেন নিজে একটি TypeScript project-এর folder structure তৈরি করতে পারো, এক ফাইল থেকে অন্য ফাইলের function/type/class ব্যবহার করতে পারো এবং React ও Next.js project-এ একই ধারণা প্রয়োগ করতে পারো।

## 1. Module কী এবং কেন প্রয়োজন?

ধরো, তোমার ecommerce project-এ নিচের সবকিছু একটি ফাইলে লেখা আছে:

```
main.ts
├── Product type
├── Order type
├── ProductService class
├── OrderService class
├── formatPrice() function
├── validateEmail() function
└── Application code
```

এভাবে project বড় হলে ফাইলটি বোঝা, পরীক্ষা করা এবং পরিবর্তন করা কঠিন হয়।

আমরা বরং দায়িত্ব অনুযায়ী ফাইল ভাগ করব:

main.ts

Application entry point

types/

Data shapes ও contracts

services/

Business logic

utils/

Reusable helper functions

config/

Configuration ও constants

এখানে প্রতিটি ফাইলের নির্দিষ্ট দায়িত্ব আছে। এইভাবে ফাইল ভাগ করাকে modular architecture বলা হয়।

## 2. `export` এবং `import` কী?

একটি ফাইলের কোনো function, variable, type, interface বা class অন্য ফাইলে ব্যবহার করতে চাইলে সাধারণত সেটিকে `export` করতে হয় এবং ব্যবহারকারী ফাইলে `import` করতে হয়।

### Named export

`src/utils/formatPrice.ts`

```
export function formatPrice(price: number): string {
  return `৳${price.toFixed(2)}`;
}

export const TAX_RATE = 0.15;
```

`src/main.ts`

```
import { formatPrice, TAX_RATE } from "./utils/formatPrice";

console.log(formatPrice(1500));
console.log(TAX_RATE);
```

Output:

```
৳1500.00
0.15
```

খেয়াল করো:

- `export` দিয়ে function ও constant অন্য ফাইলে ব্যবহারের উপযোগী করেছি।
- `import { ... }` দিয়ে তাদের নাম ধরে এনেছি।
- `./utils/formatPrice` হলো বর্তমান ফাইলের তুলনায় relative module path।
- এই উদাহরণে import path-এ `.ts` extension লেখা হয়নি।

গুরুত্বপূর্ণ: Named export-এর ক্ষেত্রে সাধারণত export করা নামের সঙ্গে import করা নাম মিলতে হয়। Alias ব্যবহার করলে নাম বদলানো যায়:

```
import { formatPrice as priceFormatter } from "./utils/formatPrice";

console.log(priceFormatter(500));
```

এখানে `formatPrice`-কে `priceFormatter` নামে ব্যবহার করা হচ্ছে।

## 3. Named export বনাম Default export

TypeScript-এ export করার দুটি প্রচলিত পদ্ধতি আছে।

### পদ্ধতি A: Named export

`src/services/ProductService.ts`

```
export class ProductService {
  getProducts(): string[] {
    return ["Laptop", "Keyboard", "Mouse"];
  }
}
```

Import:

```
import { ProductService } from "./services/ProductService";

const service = new ProductService();

console.log(service.getProducts());
```

### পদ্ধতি B: Default export

`src/services/ProductService.ts`

```
export default class ProductService {
  getProducts(): string[] {
    return ["Laptop", "Keyboard", "Mouse"];
  }
}
```

Import:

```
import ProductService from "./services/ProductService";

const service = new ProductService();

console.log(service.getProducts());
```

এখানে `{}` ব্যবহার করা হয়নি, কারণ এটি default export।

| বিষয়          | Named export                | Default export                           |
| ------------- | --------------------------- | ---------------------------------------- |
| একটি ফাইলে    | একাধিক হতে পারে             | সর্বোচ্চ একটি                            |
| Import syntax | `import { ProductService }` | `import ProductService`                  |
| Import alias  | `as` দিয়ে                   | import-এর সময় যেকোনো local নাম দেওয়া যায় |
| উপযোগিতা      | একাধিক public item          | ফাইলের প্রধান item                       |

আমার পরামর্শ: এই কোর্সের project-এ type, utility ও service-এর জন্য named export ব্যবহার করব। এতে import-এ কোন item ব্যবহার হচ্ছে, তা স্পষ্ট থাকে। Default export-ও বৈধ এবং React/Next.js-এ কিছু জায়গায় প্রচলিত।

## 4. Type ও Interface-কে আলাদা module-এ রাখা

বড় project-এ একই `Product` type অনেক জায়গায় লাগতে পারে। যেমন `ProductService`, `OrderService`, API handler এবং UI component-এ।

তাই type-টি এক জায়গায় রাখব।

`src/types/product.ts`

```
export interface Product {
  readonly id: number;
  name: string;
  price: number;
  stock: number;
}

export type ProductStatus = "available" | "out-of-stock";
```

এখন অন্য ফাইলে:

`src/services/ProductService.ts`

```
import type { Product, ProductStatus } from "../types/product";

export class ProductService {
  constructor(private products: Product[]) {}

  getAll(): Product[] {
    return this.products;
  }

  getStatus(product: Product): ProductStatus {
    return product.stock > 0 ? "available" : "out-of-stock";
  }
}
```

এখানে নতুন দুটি বিষয়:

- `import type` বোঝায় যে আমরা type-level information আনছি।
- `../types/product` মানে বর্তমান `services` ফোল্ডার থেকে এক ধাপ উপরে গিয়ে `types` ফোল্ডারে প্রবেশ করা।

TypeScript compile হওয়ার সময় type-only import সাধারণত JavaScript runtime dependency হিসেবে থাকে না। এতে type এবং runtime code-এর পার্থক্য স্পষ্ট হয়।

### TypeScript-এর গুরুত্বপূর্ণ নিয়ম

`import type` দিয়ে type বা interface import করো:

```
import type { Product } from "../types/product";
```

আর class-কে runtime-এ instantiate করতে হলে সাধারণ import প্রয়োজন:

```
import { ProductService } from "../services/ProductService";

const service = new ProductService([]);
```

একটি class একই সঙ্গে type এবং runtime value হিসেবে কাজ করতে পারে। তাই সেটিকে কীভাবে ব্যবহার করছ, তার ওপর import-এর ধরন নির্ভর করে।

## 5. Reusable utility function তৈরি

Utility হলো এমন ছোট helper function, যা একাধিক জায়গায় ব্যবহার করা যায় এবং সাধারণত কোনো service বা UI-এর নির্দিষ্ট business responsibility বহন করে না।

`src/utils/formatPrice.ts`

```
export function formatPrice(price: number): string {
  if (!Number.isFinite(price)) {
    throw new Error("Price must be a finite number");
  }

  return `৳${price.toFixed(2)}`;
}
```

`src/utils/calculateDiscount.ts`

```
export function calculateDiscount(
  price: number,
  discountPercent: number
): number {
  if (price < 0) {
    throw new Error("Price cannot be negative");
  }

  if (discountPercent < 0 || discountPercent > 100) {
    throw new Error("Discount must be between 0 and 100");
  }

  return price * (1 - discountPercent / 100);
}
```

এবার `main.ts`:

```
import { formatPrice } from "./utils/formatPrice";
import { calculateDiscount } from "./utils/calculateDiscount";

const finalPrice = calculateDiscount(2000, 10);

console.log(formatPrice(finalPrice));
```

Output:

```
৳1800.00
```

একই utility অনেক service বা component থেকে ব্যবহার করা যায়। ফলে একই logic বারবার লিখতে হয় না।

## 6. একটি পরিষ্কার TypeScript project structure

এখন আমরা আগের ecommerce উদাহরণকে একটু বড় করে সাজাব।

```
typescript-course/
├── src/
│   ├── types/
│   │   ├── product.ts
│   │   └── order.ts
│   ├── services/
│   │   ├── ProductService.ts
│   │   └── OrderService.ts
│   ├── utils/
│   │   ├── formatPrice.ts
│   │   └── calculateDiscount.ts
│   ├── config/
│   │   └── app.ts
│   └── main.ts
├── package.json
└── tsconfig.json
```

প্রতিটি ফোল্ডারের দায়িত্ব:

| Folder      | দায়িত্ব                                       |
| ----------- | --------------------------------------------- |
| `types/`    | Interface, type alias ও shared data contracts |
| `services/` | Business logic ও কাজ সম্পাদনের নিয়ম           |
| `utils/`    | Reusable helper functions                     |
| `config/`   | Application constants ও configuration         |
| `main.ts`   | Application চালু করা ও module-গুলো একত্র করা  |

একটি ছোট project-এ এত ফোল্ডার বাধ্যতামূলক নয়। Project-এর আকার ও জটিলতা অনুযায়ী structure তৈরি করবে।

## 7. হাতে-কলমে সম্পূর্ণ mini project

এখন আমরা এমন একটি mini project বানাব, যেখানে এক ফাইল থেকে অন্য ফাইলে type, class ও utility import করে কাজ করব।

### Step 1 — Product type

`src/types/product.ts`

```
export interface Product {
  readonly id: number;
  name: string;
  price: number;
  stock: number;
}
```

### Step 2 — Application configuration

`src/config/app.ts`

```
export const APP_NAME = "TypeScript Shop";

export const CURRENCY = "BDT";

export const MAX_DISCOUNT_PERCENT = 80;
```

### Step 3 — Price utilities

`src/utils/formatPrice.ts`

```
export function formatPrice(price: number): string {
  return new Intl.NumberFormat("en-BD", {
    style: "currency",
    currency: "BDT",
  }).format(price);
}
```

`src/utils/calculateDiscount.ts`

```
import { MAX_DISCOUNT_PERCENT } from "../config/app";

export function calculateDiscount(
  price: number,
  discountPercent: number
): number {
  if (price < 0) {
    throw new Error("Price cannot be negative");
  }

  if (
    discountPercent < 0 ||
    discountPercent > MAX_DISCOUNT_PERCENT
  ) {
    throw new Error("Invalid discount percentage");
  }

  return price - (price * discountPercent) / 100;
}
```

### Step 4 — Product service

`src/services/ProductService.ts`

```
import type { Product } from "../types/product";

export class ProductService {
  private products: Product[];

  constructor(initialProducts: Product[] = []) {
    this.products = initialProducts.map((product) => ({
      ...product,
    }));
  }

  getAll(): Product[] {
    return this.products.map((product) => ({ ...product }));
  }

  getById(id: number): Product | undefined {
    const product = this.products.find((item) => item.id === id);

    return product ? { ...product } : undefined;
  }

  add(product: Product): void {
    const alreadyExists = this.products.some(
      (item) => item.id === product.id
    );

    if (alreadyExists) {
      throw new Error(`Product ID ${product.id} already exists`);
    }

    if (product.price < 0 || product.stock < 0) {
      throw new Error("Price and stock cannot be negative");
    }

    this.products.push({ ...product });
  }
}
```

এখানে `ProductService` শুধু product-সংক্রান্ত কাজ করছে। Price formatting বা discount calculation-এর দায়িত্ব এই class-এর নয়।

### Step 5 — Main file থেকে সব module ব্যবহার

`src/main.ts`

```
import { APP_NAME } from "./config/app";
import { ProductService } from "./services/ProductService";
import { calculateDiscount } from "./utils/calculateDiscount";
import { formatPrice } from "./utils/formatPrice";
import type { Product } from "./types/product";

const products: Product[] = [
  {
    id: 1,
    name: "Keyboard",
    price: 2000,
    stock: 10,
  },
  {
    id: 2,
    name: "Mouse",
    price: 1000,
    stock: 15,
  },
];

const productService = new ProductService(products);

console.log(`Welcome to ${APP_NAME}`);
console.log("--- Product List ---");

for (const product of productService.getAll()) {
  const discountedPrice = calculateDiscount(product.price, 10);

  console.log(`Name: ${product.name}`);
  console.log(`Original: ${formatPrice(product.price)}`);
  console.log(`After 10% discount: ${formatPrice(discountedPrice)}`);
  console.log(`Stock: ${product.stock}`);
  console.log("--------------------");
}

const foundProduct = productService.getById(1);

if (foundProduct) {
  console.log(`Found product: ${foundProduct.name}`);
}
```

### Step 6 — Project চালাও

আগের course setup অনুযায়ী project root-এ terminal খুলে চালাও:

```
npm run dev
```

যদি `dev` script আগে তৈরি না করা থাকে, `package.json`-এ যোগ করো:

```
{
  "scripts": {
    "dev": "tsx watch src/main.ts",
    "build": "tsc",
    "start": "node dist/main.js",
    "typecheck": "tsc --noEmit"
  }
}
```

তারপর:

```
npm run typecheck
npm run build
npm start
```

`typecheck` type error পরীক্ষা করবে, `build` JavaScript তৈরি করবে এবং `start` compiled program চালাবে।

`package.json`-এ আগে থেকেই অন্যান্য scripts থাকলে সেগুলো মুছে না দিয়ে শুধু প্রয়োজনীয় scripts যোগ করবে।

একটি সম্ভাব্য output:

```
Welcome to TypeScript Shop
--- Product List ---
Name: Keyboard
Original: BDT 2,000.00
After 10% discount: BDT 1,800.00
Stock: 10
--------------------
Name: Mouse
Original: BDT 1,000.00
After 10% discount: BDT 900.00
Stock: 15
--------------------
Found product: Keyboard
```

Locale ও Node.js/ICU সংস্করণ অনুযায়ী currency formatting-এর output সামান্য আলাদা হতে পারে।

## 8. Barrel file — `index.ts` দিয়ে imports সহজ করা

ধরো, অনেক ফাইল থেকে utilities import করতে হচ্ছে:

```
import { formatPrice } from "./utils/formatPrice";
import { calculateDiscount } from "./utils/calculateDiscount";
```

এগুলো একটি `index.ts` ফাইলের মাধ্যমে export করা যায়।

`src/utils/index.ts`

```
export { formatPrice } from "./formatPrice";
export { calculateDiscount } from "./calculateDiscount";
```

এখন `main.ts`-এ:

```
import {
  formatPrice,
  calculateDiscount,
} from "./utils";
```

এটিই barrel file-এর একটি সাধারণ ব্যবহার।

একইভাবে `src/types/index.ts`:

```
export type { Product } from "./product";
```

তারপর:

```
import type { Product } from "./types";
```

সতর্কতা: প্রতিটি ফোল্ডারে `index.ts` তৈরি করা বাধ্যতামূলক নয়। বড় project-এ barrel file অনেক import সহজ করতে পারে, কিন্তু অতিরিক্ত barrel file circular dependency ও dependency trace করা কঠিন করতে পারে। প্রয়োজন অনুযায়ী ব্যবহার করবে।

## 9. Module path ও TypeScript configuration

আমরা এ পর্যন্ত ব্যবহার করেছি:

```
import { ProductService } from "./services/ProductService";
import type { Product } from "../types/product";
```

Path-এর অর্থ:

- `./` — বর্তমান ফোল্ডার।
- `../` — এক ধাপ উপরের ফোল্ডার।
- `../../` — দুই ধাপ উপরের ফোল্ডার।

TypeScript project-এ `module` ও `moduleResolution` কীভাবে নির্ধারিত হবে, তা তোমার runtime ও build setup-এর ওপর নির্ভর করে।

আগের CommonJS course setup-এ `tsconfig.json`-এর প্রাসঙ্গিক অংশ এমন হতে পারে:

```
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "CommonJS",
    "moduleResolution": "Node",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

এই configuration আগের CommonJS setup-এর জন্য। Node.js-এর native ESM বা আধুনিক bundler-based project-এ configuration ভিন্ন হতে পারে। বিশেষ করে Node.js ESM-এ import path ও file extension-এর নিয়ম আলাদা হতে পারে।

React/Vite ও Next.js project-এ তাদের framework-এর উপযোগী configuration ব্যবহার করবে; শুধু এই উদাহরণ দেখে পুরো `tsconfig.json` প্রতিস্থাপন করবে না।

## 10. Circular dependency — একটি গুরুত্বপূর্ণ সমস্যা

ধরো:

- `ProductService.ts` import করছে `OrderService.ts` থেকে।
- `OrderService.ts` আবার import করছে `ProductService.ts` থেকে।

এতে circular dependency তৈরি হতে পারে।

ProductService.ts

দুই দিকেই dependency

OrderService.ts

Circular dependency সবসময় error সৃষ্টি করে না, কিন্তু module initialization, testing এবং code বোঝার ক্ষেত্রে সমস্যা তৈরি করতে পারে।

ভালো পদ্ধতি হলো:

- Shared type আলাদা `types/` module-এ রাখা।
- কোনো service-কে অপ্রয়োজনে অন্য service-এর ওপর নির্ভরশীল না করা।
- প্রয়োজন হলে shared logic আলাদা utility বা domain module-এ সরানো।
- Dependency-কে যতটা সম্ভব একমুখী রাখা।

উদাহরণস্বরূপ, `ProductService` ও `OrderService`—দুটিই যদি `Product` interface ব্যবহার করে, তবে interface-টি `types/product.ts`-এ থাকবে। এক service-কে অন্য service import করতে হবে না, যদি তাদের কাজের জন্য সেটি প্রয়োজন না হয়।

## 11. React ও Next.js-এ এই ধারণা কীভাবে কাজে লাগবে?

একটি React project-এ একই architecture ব্যবহার করা যায়:

```
src/
├── types/
│   └── product.ts
├── services/
│   └── productService.ts
├── utils/
│   └── formatPrice.ts
├── components/
│   └── ProductCard.tsx
└── App.tsx
```

`ProductCard.tsx`:

```
import type { Product } from "../types/product";
import { formatPrice } from "../utils/formatPrice";

type ProductCardProps = {
  product: Product;
  onAddToCart: (productId: number) => void;
};

export function ProductCard({
  product,
  onAddToCart,
}: ProductCardProps) {
  return (
    <article>
      <h2>{product.name}</h2>
      <p>{formatPrice(product.price)}</p>

      <button
        onClick={() => onAddToCart(product.id)}
        disabled={product.stock === 0}
      >
        Add to cart
      </button>
    </article>
  );
}
```

এখানে:

- `types/`-এ shared type আছে।
- `utils/`-এ reusable formatting logic আছে।
- `components/`-এ UI আছে।
- `onAddToCart` callback-এর মাধ্যমে parent component নিজের cart state পরিবর্তন করতে পারে।

Next.js-এও একই নীতি প্রযোজ্য। তবে server-only code, client components এবং `server-only`/`use client` boundary ঠিকভাবে মানতে হবে। শুধু folder আলাদা করলেই server ও client code নিরাপদে একে অন্যকে import করতে পারে না।

## 12. Practice tasks

এগুলো নিজে করে দেখো।

### M01.15 Practice Checklist

0/6 complete

1\. একটি shared type তৈরি করো

src/types/category.ts-এ Category interface export করো; id, name ও description properties রাখো।

2\. একটি utility তৈরি করো

src/utils/formatDate.ts-এ Date গ্রহণ করে string ফেরত দেয় এমন function export করো।

3\. Named export ব্যবহার করো

দুটি utility একই ফাইলে তৈরি করে named import দিয়ে main.ts-এ ব্যবহার করো।

4\. ProductService উন্নত করো

getById() এবং add() method আলাদা service file-এ রাখো এবং Product type import করো।

5\. Barrel file তৈরি করো

utils/index.ts থেকে দুইটি utility export করো এবং main.ts থেকে সেগুলো import করো।

6\. Dependency পরীক্ষা করো

কোন ফাইল কাকে import করছে তার তালিকা তৈরি করো এবং circular dependency আছে কি না যাচাই করো।

## 13. Quiz — নিজেকে যাচাই করো

1\. অন্য ফাইল থেকে একটি function ব্যবহার করতে কী প্রয়োজন?

শুধু console.log()

সাধারণত export ও import

শুধু interface

2\. কোনটি type-only import?

import type { Product } from "./product"

import Product from "./product"

require("./product")

3\. \`../types/product\`-এর \`../\` কী বোঝায়?

বর্তমান ফোল্ডার

এক ধাপ উপরের ফোল্ডার

project-এর root নিশ্চিতভাবে

4\. Barrel file-এর সাধারণ নাম কী?

main.ts

package.json

index.ts

5\. Circular dependency বলতে কী বোঝায়?

একটি ফাইলের কোনো export নেই

দুটি বা একাধিক module পরস্পরের ওপর নির্ভর করে

একটি function দুবার চলে

উত্তর যাচাই করো

## এই লেসনের মূল কথা

- `export` দিয়ে module-এর item অন্য ফাইলে ব্যবহারের উপযোগী করা হয়।
- `import` দিয়ে সেই item ব্যবহার করা হয়।
- `import type` type-only dependency বোঝায়।
- `types/`, `services/`, `utils/` আলাদা রাখলে দায়িত্ব স্পষ্ট থাকে।
- Barrel file import সহজ করে, তবে অতিরিক্ত ব্যবহার প্রয়োজন নেই।
- Project-এর module system ও framework অনুযায়ী import path এবং TypeScript configuration ঠিক করতে হয়।

পরবর্তী লেসন হবে M01.16 — TypeScript Error Handling, Exceptions, Async/Await & Promises Deep Dive। সেখানে `try/catch`, `unknown` error typing, Promise, `async/await`, API error handling এবং বাস্তব TypeScript service-এ error management শিখব।

---------
# M01.16 — TypeScript Error Handling, Exceptions, Async/Await & Promises Deep Dive

এই লেসনে আমরা শিখব কীভাবে TypeScript application-এ error handle করতে হয়, asynchronous কাজ পরিচালনা করতে হয় এবং API থেকে data আনার সময় application crash না করে সঠিকভাবে error দেখাতে হয়।

আগের লেসনে আমরা `ProductService` ও modular architecture তৈরি করেছি। এবার সেই service-কে আরও বাস্তবসম্মত করব।

এই লেসনের শেষে তুমি পারবে:

- `try/catch/finally` ব্যবহার করে error handle করতে।
- কেন `catch`-এর error-কে `unknown` হিসেবে বিবেচনা করা উচিত, তা বুঝতে।
- `Promise`, `async` ও `await` ব্যবহার করতে।
- `Promise<T>` দিয়ে asynchronous function-এর return type লিখতে।
- API error, HTTP status এবং invalid response সামলাতে।
- Service, React component ও API layer-এ আলাদা error-handling strategy তৈরি করতে।

## 1. Error কী এবং কেন handle করতে হয়?

ধরো, একটি ecommerce application-এ ব্যবহারকারী product দেখতে চায়। কিন্তু server বন্ধ, network unavailable, product পাওয়া যাচ্ছে না অথবা API ভুল data পাঠাচ্ছে।

Error handle না করলে application অপ্রত্যাশিতভাবে কাজ করতে পারে।

```
function divide(a: number, b: number): number {
  return a / b;
}

console.log(divide(10, 0));
```

TypeScript এই code-এ compile-time error দেয় না। JavaScript-এ ফলাফল হবে:

```
Infinity
```

কিন্তু আমাদের business rule অনুযায়ী শূন্য দিয়ে ভাগ করা নিষিদ্ধ। তাই runtime validation দরকার।

```
function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }

  return a / b;
}

console.log(divide(10, 2)); // 5
console.log(divide(10, 0)); // throws Error
```

এখানে `throw` দিয়ে error তৈরি করে caller-এর কাছে পাঠানো হয়েছে।

মনে রাখবে: TypeScript-এর type checking runtime error বন্ধ করার নিশ্চয়তা দেয় না। Runtime-এ আসা data ও business rules যাচাই করতে হয়।

## 2. `try`, `catch` এবং `finally`

`try`-এর মধ্যে এমন code রাখা হয় যেখানে error হতে পারে। `catch` error handle করে, আর `finally` সাধারণত সফলতা বা ব্যর্থতা—দুই ক্ষেত্রেই চলে।

```
function parseAge(value: string): number {
  const age = Number(value);

  if (!Number.isInteger(age) || age < 0) {
    throw new Error("Age must be a non-negative integer");
  }

  return age;
}

try {
  const age = parseAge("twenty");
  console.log("Age:", age);
} catch (error: unknown) {
  console.log("Something went wrong.");

  if (error instanceof Error) {
    console.log(error.message);
  }
} finally {
  console.log("Operation finished.");
}
```

Output:

```
Something went wrong.
Age must be a non-negative integer
Operation finished.
```

এখানে `catch (error: unknown)` ইচ্ছাকৃতভাবে ব্যবহার করা হয়েছে।

## 3. কেন `catch`-এ `unknown` ব্যবহার করব?

JavaScript-এ শুধু `Error` object-ই throw করা সম্ভব, এমন নয়। কেউ string, number কিংবা অন্য কোনো value-ও throw করতে পারে।

```
throw new Error("Something failed");
throw "Network failed";
throw 404;
```

তাই TypeScript-এ ধরা error-কে সরাসরি `Error` ধরে নেওয়া নিরাপদ নয়।

### তিনটি type-এর পার্থক্য

### `any`

যেকোনো operation অনুমোদিত

ভুল property access-ও type checker সাধারণত আটকাবে না। Error handling-এ এড়িয়ে চলা ভালো।

### `unknown`

আগে যাচাই, পরে ব্যবহার

`instanceof Error` বা `typeof` দিয়ে type narrow করতে হয়। Error-এর জন্য নিরাপদ default।

### `Error`

নির্দিষ্ট error object

`message`, `name` এবং stack information-এর মতো property থাকে।

একটি reusable helper লিখি:

`src/utils/getErrorMessage.ts`

```
export function getErrorMessage(error: unknown): string {
  if (error instanceof Error) {
    return error.message;
  }

  if (typeof error === "string") {
    return error;
  }

  return "An unexpected error occurred";
}
```

এখন যেকোনো error-কে নিরাপদে message-এ রূপান্তর করতে পারি:

```
import { getErrorMessage } from "./utils/getErrorMessage";

try {
  throw new Error("Product not found");
} catch (error: unknown) {
  console.log(getErrorMessage(error));
}
```

Output:

```
Product not found
```

একটি বিষয় খেয়াল রাখবে: `unknown` থেকে message বের করলেই error-এর আসল কারণ যাচাই হয়ে যায় না। এটি শুধু value-টিকে নিরাপদে handle করতে সাহায্য করে।

## 4. Custom Error class তৈরি করা

বাস্তব project-এ সব error একই ধরনের নয়। যেমন:

- Product পাওয়া যায়নি।
- User-এর permission নেই।
- API server error দিয়েছে।
- Request-এর data invalid।
- Network connection ব্যর্থ হয়েছে।

এগুলো আলাদা করতে custom error class ব্যবহার করতে পারি।

`src/errors/AppError.ts`

```
export class AppError extends Error {
  constructor(
    message: string,
    public readonly statusCode: number,
    public readonly code: string
  ) {
    super(message);

    this.name = "AppError";
    Object.setPrototypeOf(this, new.target.prototype);
  }
}
```

এখন `ProductNotFoundError` তৈরি করি।

`src/errors/ProductNotFoundError.ts`

```
import { AppError } from "./AppError";

export class ProductNotFoundError extends AppError {
  constructor(productId: number) {
    super(
      `Product with ID ${productId} was not found`,
      404,
      "PRODUCT_NOT_FOUND"
    );

    this.name = "ProductNotFoundError";
  }
}
```

Service-এ ব্যবহার:

```
import { ProductNotFoundError } from "../errors/ProductNotFoundError";

function getProductName(id: number): string {
  const products = [
    { id: 1, name: "Keyboard" },
    { id: 2, name: "Mouse" },
  ];

  const product = products.find((item) => item.id === id);

  if (!product) {
    throw new ProductNotFoundError(id);
  }

  return product.name;
}

try {
  console.log(getProductName(10));
} catch (error: unknown) {
  if (error instanceof ProductNotFoundError) {
    console.log(error.statusCode); // 404
    console.log(error.code); // PRODUCT_NOT_FOUND
  }
}
```

Custom error-এর সুবিধা হলো, caller শুধু message-এর ওপর নির্ভর না করে error-এর ধরন ও code অনুযায়ী সিদ্ধান্ত নিতে পারে।

তবে প্রতিটি error-এর জন্য class বানানোর প্রয়োজন নেই। একাধিক error-এর জন্য আলাদা handling প্রয়োজন হলেই custom class বেশি উপযোগী।

## 5. Promise কী?

JavaScript-এ কোনো কাজ ভবিষ্যতে শেষ হবে—এমন অবস্থাকে represent করতে `Promise` ব্যবহার করা হয়।

উদাহরণ:

- API থেকে data আনা।
- Database query করা।
- File পড়া।
- অন্য asynchronous operation-এর ফলাফলের অপেক্ষা করা।

Promise-এর তিনটি state আছে:

Pending

কাজ এখনো শেষ হয়নি

Fulfilled

কাজ সফল হয়েছে

Rejected

কাজ ব্যর্থ হয়েছে

একটি সাধারণ Promise:

```
const result: Promise<string> = new Promise((resolve) => {
  resolve("Data loaded");
});

result.then((value) => {
  console.log(value);
});
```

Output:

```
Data loaded
```

এখানে:

- `Promise<string>` মানে Promise সফল হলে তার fulfillment value হবে `string`।
- `resolve()` Promise-কে fulfilled করে।
- `reject()` Promise-কে rejected করে।
- `.then()` সফল ফলাফল handle করে।
- `.catch()` rejection handle করতে পারে।

মনে রাখবে, Promise-এর `resolve()` ও `reject()`-কে বারবার call করলেও প্রথম settlement-ই কার্যকর হয়।

### Promise-এর type কীভাবে লিখব?

```
function getUsername(): Promise<string> {
  return Promise.resolve("Atiar");
}

function getUserAge(): Promise<number> {
  return Promise.resolve(25);
}
```

এখানে `Promise<string>` এবং `Promise<number>` দুটি ভিন্ন return type।

যদি কোনো asynchronous function-এর return type হয় `Promise<Product[]>`, তাহলে তার ফলাফল হবে `Product`-এর array—তবে Promise সফলভাবে resolve হওয়ার পরে।

## 6. `async` এবং `await`

Promise-এর সঙ্গে কাজ করার আরও সহজ উপায় হলো `async/await`।

```
function getProduct(): Promise<string> {
  return Promise.resolve("Keyboard");
}

async function main(): Promise<void> {
  const product = await getProduct();

  console.log(product);
}

main();
```

Output:

```
Keyboard
```

এখানে:

- `async` function-কে Promise-returning function হিসেবে কাজ করতে দেয়।
- `await` একটি Promise-এর ফলাফলের জন্য অপেক্ষা করে।
- `await`-এর পরে পাওয়া value হলো resolved value, Promise object নয়।
- `async` function-এর return type সাধারণত `Promise<T>` হয়।

উদাহরণ:

```
async function getPrice(): Promise<number> {
  return 1500;
}
```

এটি কার্যত `Promise<number>` resolve করে `1500` value-তে।

### Promise chaining বনাম async/await

Promise chaining:

```
getProduct()
  .then((product) => {
    console.log(product);
  })
  .catch((error: unknown) => {
    console.error(error);
  });
```

একই কাজ `async/await` দিয়ে:

```
async function main(): Promise<void> {
  try {
    const product = await getProduct();
    console.log(product);
  } catch (error: unknown) {
    console.error(error);
  }
}

void main();
```

`async/await` অনেক সময় control flow পড়া সহজ করে, বিশেষ করে যখন একাধিক asynchronous কাজের ফলাফল পরপর প্রয়োজন হয়।

## 7. Async function-এ `try/catch`

একটি সাধারণ উদাহরণ:

```
function fetchProductName(): Promise<string> {
  return Promise.reject(new Error("Server unavailable"));
}

async function main(): Promise<void> {
  try {
    const name = await fetchProductName();
    console.log(name);
  } catch (error: unknown) {
    console.log("Could not load product:", getErrorMessage(error));
  }
}
```

এখানে Promise reject হলে `await` সেই rejection-কে throw করা error-এর মতো `catch` block-এ পাঠায়।

কিন্তু এই code:

```
async function loadData(): Promise<void> {
  fetchProductName();
}
```

এখানে Promise-টি `await` করা হয়নি এবং rejection-ও handle করা হয়নি। ফলে rejected Promise unhandled থেকে যেতে পারে।

নিয়ম: কোনো Promise ব্যর্থ হতে পারে এবং তার ফলাফল গুরুত্বপূর্ণ হলে সেটিকে `await` করে error handle করো, অথবা `.catch()` দিয়ে rejection সামলাও।

## 8. একাধিক async কাজ চালানো

ধরো, product list ও category list—দুটি আলাদা API থেকে আনতে হবে।

দুটির ফলাফল একে অপরের ওপর নির্ভরশীল না হলে sequential অপেক্ষার বদলে `Promise.all()` ব্যবহার করতে পারি।

```
async function loadDashboard(): Promise<void> {
  try {
    const [products, categories] = await Promise.all([
      getProducts(),
      getCategories(),
    ]);

    console.log(products);
    console.log(categories);
  } catch (error: unknown) {
    console.error(getErrorMessage(error));
  }
}
```

এখানে `getProducts()` এবং `getCategories()`-কে Promise-returning function হিসেবে ধরে নেওয়া হয়েছে।

- `Promise.all()` সব Promise সফল হলে সব result দেয়।
- কোনো একটি Promise reject হলে `Promise.all()` reject হয়।
- একটি Promise ব্যর্থ হলেও অন্য কাজগুলো স্বয়ংক্রিয়ভাবে cancel হয় না।

যদি প্রতিটি কাজের ফলাফল আলাদাভাবে জানতে চাও, তাহলে `Promise.allSettled()` উপযোগী হতে পারে।

```
const results = await Promise.allSettled([
  getProducts(),
  getCategories(),
]);

for (const result of results) {
  if (result.status === "fulfilled") {
    console.log("Success:", result.value);
  } else {
    console.log("Failed:", getErrorMessage(result.reason));
  }
}
```

এটি dashboard-এর মতো জায়গায় কাজে লাগে, যেখানে একটি section ব্যর্থ হলেও অন্য section-এর data দেখাতে চাও।

## 9. API error handling — `fetch()` দিয়ে বাস্তব উদাহরণ

এখন সবচেয়ে গুরুত্বপূর্ণ অংশ: HTTP API থেকে data আনা।

ধরো, backend এই ধরনের JSON পাঠায়:

```
{
  "id": 1,
  "name": "Keyboard",
  "price": 2000,
  "stock": 10
}
```

আমরা TypeScript-এ `Product` interface ব্যবহার করব।

`src/types/product.ts`

```
export interface Product {
  id: number;
  name: string;
  price: number;
  stock: number;
}
```

### একটি গুরুত্বপূর্ণ ভুল

এভাবে লিখলে:

```
const response = await fetch("/api/products/1");
const product = (await response.json()) as Product;
```

TypeScript-কে বলা হচ্ছে, “এই data-কে Product হিসেবে ধরো।” কিন্তু API সত্যিই সঠিক `Product` পাঠিয়েছে কি না, তা যাচাই করা হচ্ছে না।

`as Product` runtime validation নয়।

### সঠিক পদ্ধতি: API data validate করা

`src/utils/isProduct.ts`

```
import type { Product } from "../types/product";

export function isProduct(value: unknown): value is Product {
  if (typeof value !== "object" || value === null) {
    return false;
  }

  if (
    !("id" in value) ||
    !("name" in value) ||
    !("price" in value) ||
    !("stock" in value)
  ) {
    return false;
  }

  return (
    typeof value.id === "number" &&
    Number.isInteger(value.id) &&
    typeof value.name === "string" &&
    typeof value.price === "number" &&
    Number.isFinite(value.price) &&
    typeof value.stock === "number" &&
    Number.isInteger(value.stock) &&
    value.stock >= 0
  );
}
```

এই function শুধু তখনই `true` দেবে, যখন প্রয়োজনীয় properties-এর type ও কিছু মৌলিক constraint ঠিক থাকবে। বাস্তব application-এ price-এর non-negative constraint, ID-এর সীমা এবং অন্যান্য business rules-ও যোগ করতে পারো।

### API service তৈরি করি

`src/services/productApi.ts`

```
import type { Product } from "../types/product";
import { isProduct } from "../utils/isProduct";
import { AppError } from "../errors/AppError";

export async function fetchProduct(
  id: number
): Promise<Product> {
  let response: Response;

  try {
    response = await fetch(`/api/products/${id}`);
  } catch {
    throw new AppError(
      "Network request failed",
      0,
      "NETWORK_ERROR"
    );
  }

  if (!response.ok) {
    throw new AppError(
      `Failed to load product: HTTP ${response.status}`,
      response.status,
      "HTTP_ERROR"
    );
  }

  let data: unknown;

  try {
    data = await response.json();
  } catch {
    throw new AppError(
      "Server returned invalid JSON",
      response.status,
      "INVALID_JSON"
    );
  }

  if (!isProduct(data)) {
    throw new AppError(
      "Server returned an invalid product",
      response.status,
      "INVALID_PRODUCT"
    );
  }

  return data;
}
```

এই service-এ আমরা আলাদাভাবে handle করেছি:

1. Network failure।
2. HTTP failure যেমন 404 বা 500।
3. JSON parse failure।
4. JSON-এর shape ভুল হওয়া।
5. সফল হলে validated `Product` return করা।

খেয়াল রাখবে: `fetch()` সাধারণত HTTP 404 বা 500-এর জন্য Promise reject করে না। তাই `response.ok` পরীক্ষা করতে হয়। Network failure-এর মতো সমস্যায় `fetch()` reject করতে পারে।

এখানে network request ব্যর্থ হলে HTTP status `0` দেওয়া হয়েছে। এটি একটি application-defined sentinel value; এটি প্রকৃত HTTP status নয়। UI বা logging-এ `code` দেখে network error চেনা ভালো।

## 10. Service error এবং UI error আলাদা রাখা

Service-এর কাজ data আনা ও error সম্পর্কে তথ্য দেওয়া। UI-এর কাজ ব্যবহারকারীকে বোঝানো যে কী ঘটেছে।

`src/main.ts`

```
import { fetchProduct } from "./services/productApi";
import { getErrorMessage } from "./utils/getErrorMessage";

async function main(): Promise<void> {
  try {
    const product = await fetchProduct(1);

    console.log("Product loaded:", product.name);
    console.log("Price:", product.price);
  } catch (error: unknown) {
    console.error("Could not load product:", getErrorMessage(error));
  }
}

void main();
```

এখানে `void main()` মানে আমরা ইচ্ছাকৃতভাবে `main()`-এর returned Promise-এর value ব্যবহার করছি না। এটি নিজে থেকে error handle করে না। এই উদাহরণে `main()`-এর ভেতরে `fetchProduct()`-এর error handle করা হয়েছে।

যদি `main()`-এর ভেতরের error handling-এর বাইরে আর কোনো error বেরিয়ে আসে, তাহলে সেই rejected Promise-ও সামলাতে হবে।

## 11. React component-এ async error handling

React component-এর মধ্যে data load করার সময় সাধারণত loading, success এবং error—এই তিনটি state দরকার হয়।

```
import { useEffect, useState } from "react";
import type { Product } from "../types/product";
import { fetchProduct } from "../services/productApi";
import { getErrorMessage } from "../utils/getErrorMessage";

export function ProductDetails() {
  const [product, setProduct] = useState<Product | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let cancelled = false;

    async function loadProduct() {
      try {
        const result = await fetchProduct(1);

        if (!cancelled) {
          setProduct(result);
          setError(null);
        }
      } catch (err: unknown) {
        if (!cancelled) {
          setError(getErrorMessage(err));
        }
      } finally {
        if (!cancelled) {
          setLoading(false);
        }
      }
    }

    void loadProduct();

    return () => {
      cancelled = true;
    };
  }, []);

  if (loading) {
    return <p>Loading product...</p>;
  }

  if (error) {
    return <p role="alert">Error: {error}</p>;
  }

  if (!product) {
    return <p>Product not found.</p>;
  }

  return (
    <article>
      <h2>{product.name}</h2>
      <p>Price: {product.price}</p>
      <p>Stock: {product.stock}</p>
    </article>
  );
}
```

এই উদাহরণে `cancelled` flag component unmount হওয়ার পরে state update আটকায়। তবে এটি network request cancel করে না। Request cancel করতে `AbortController` ব্যবহার করা যায়; সেটি পরের ধাপে শেখা যাবে।

React-এ `useEffect`-এর callback সরাসরি `async` করা উচিত নয়, কারণ effect callback-এর return value cleanup function অথবা `undefined` হওয়া প্রয়োজন। তাই effect-এর ভেতরে আলাদা async function তৈরি করা হয়েছে।

আরেকটি বিষয়: এই সাধারণ example-এ product ID স্থির। বাস্তব component-এ ID পরিবর্তন হলে dependency এবং request cancellation-এর নিয়মও ঠিকভাবে সামলাতে হবে।

## 12. Advanced pattern — `Result<T, E>` দিয়ে error return করা

সব error-এর জন্য `throw` ব্যবহার করা বাধ্যতামূলক নয়। কিছু application-এ function-এর return value-তেই success অথবা failure স্পষ্টভাবে প্রকাশ করা হয়।

আগের lesson-এর discriminated union ধারণা এখানে কাজে লাগবে।

`src/types/result.ts`

```
export type Result<T, E> =
  | {
      success: true;
      data: T;
    }
  | {
      success: false;
      error: E;
    };
```

এখন একটি function লিখি:

```
import type { Result } from "../types/result";

type ValidationError = {
  message: string;
};

function validateDiscount(
  discount: number
): Result<number, ValidationError> {
  if (discount < 0 || discount > 80) {
    return {
      success: false,
      error: {
        message: "Discount must be between 0 and 80",
      },
    };
  }

  return {
    success: true,
    data: discount,
  };
}
```

ব্যবহার:

```
const result = validateDiscount(20);

if (result.success) {
  console.log("Valid discount:", result.data);
} else {
  console.log("Validation error:", result.error.message);
}
```

TypeScript `result.success` দেখে বুঝতে পারে কোন branch-এ `data` এবং কোন branch-এ `error` পাওয়া যাবে। একে discriminated union narrowing বলে।

কখন কোন পদ্ধতি ব্যবহার করবে?

| পদ্ধতি                 | কখন উপযোগী                                               |
| ---------------------- | -------------------------------------------------------- |
| `throw` + `try/catch`  | অপ্রত্যাশিত failure, network error, service failure      |
| `Result<T, E>`         | প্রত্যাশিত validation failure বা business outcome        |
| `null` / `undefined`   | কোনো item না পাওয়া স্বাভাবিক হলে                         |
| `Promise.allSettled()` | একাধিক independent async operation-এর ফল আলাদাভাবে জানতে |

সব project-এ একই pattern ব্যবহার করতে হবে না। Team-এর conventions ও application-এর প্রয়োজন অনুযায়ী নির্বাচন করবে।

## 13. Bonus — `AbortController` দিয়ে request cancel করা

কোনো component থেকে শুরু করা request আর প্রয়োজন না হলে cancel করা উপকারী হতে পারে।

```
async function fetchProducts(
  signal: AbortSignal
): Promise<unknown> {
  const response = await fetch("/api/products", { signal });

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }

  return response.json();
}
```

ব্যবহার:

```
const controller = new AbortController();

try {
  const data = await fetchProducts(controller.signal);
  console.log(data);
} catch (error: unknown) {
  if (error instanceof Error && error.name === "AbortError") {
    console.log("Request was cancelled");
  } else {
    console.error(getErrorMessage(error));
  }
}

// প্রয়োজন হলে:
// controller.abort();
```

এখানে `fetchProducts()` ইচ্ছাকৃতভাবে `unknown` return করছে, কারণ API response-এর structure এখনো validate করা হয়নি। বাস্তব service-এ validation করার পরে `Promise<Product[]>` return করাই ভালো।

## 14. Production error-handling checklist

### Production readiness

0/8

Catch block-এ error-কে unknown হিসেবে handle করি

API response-এর HTTP status পরীক্ষা করি

External JSON-কে runtime-এ validate করি

প্রয়োজনীয় Promise-এ await বা catch ব্যবহার করি

Loading, success ও error state আলাদা রাখি

ব্যবহারকারীকে নিরাপদ ও বোধগম্য error message দেখাই

Server log-এ debugging-এর জন্য যথেষ্ট তথ্য রাখি

Password, token বা secret error log-এ প্রকাশ করি না

## 15. Practice tasks

1. Custom error: `InsufficientStockError` তৈরি করো, যেখানে error code হবে `INSUFFICIENT_STOCK`।
2. Async service: `getProductById(id)`-কে `Promise<Product | undefined>` return করাও।
3. Error handling: invalid ID দিলে error throw করো এবং caller-এর মধ্যে `try/catch` দিয়ে handle করো।
4. API validation: `isProduct()`-এর মতো `isProductArray()` তৈরি করো, যা API থেকে পাওয়া array-এর প্রতিটি element যাচাই করবে।
5. Promise concurrency: দুইটি independent Promise চালিয়ে `Promise.all()` ও `Promise.allSettled()`-এর পার্থক্য পরীক্ষা করো।
6. React UI: Loading, error, empty এবং success—চারটি UI state তৈরি করো।

## 16. Final quiz

1\. \`Promise\<Product[]>\` কী বোঝায়?

সরাসরি Product array

ভবিষ্যতে Product array resolve করতে পারে এমন Promise

একটি Product class

2\. \`fetch()\` HTTP 404 পেলে সাধারণত কী হয়?

অবশ্যই Promise reject হয়

Promise resolve হয়; response.ok false থাকে

TypeScript compile ব্যর্থ হয়

3\. \`catch (error: unknown)\` কেন নিরাপদ?

সব error string হয়ে যায়

ব্যবহারের আগে error-এর type যাচাই করতে হয়

এতে কোনো runtime error সম্ভব নয়

4\. একটি Promise ব্যর্থ হলেও অন্য কাজের ফলাফল জানতে কোনটি কাজে লাগে?

Promise.allSettled()

JSON.stringify()

Object.freeze()

5\. \`as Product\` কি API response validate করে?

হ্যাঁ, runtime-এ

না, এটি শুধু type assertion

শুধু response status 200 হলে

উত্তর যাচাই করো

### এই লেসনে যা শিখলে

তুমি এখন TypeScript-এর synchronous ও asynchronous error handling-এর মৌলিক ভিত্তি জানো: `try/catch`, `unknown`, custom error, `Promise<T>`, `async/await`, API response validation, এবং React UI-তে error state পরিচালনা।

পরবর্তী লেসন হবে M01.17 — TypeScript Compiler, `tsconfig.json`, Strict Mode & Build Configuration Deep Dive। সেখানে `strict`, `noImplicitAny`, `strictNullChecks`, `target`, `module`, `moduleResolution`, `outDir`, `rootDir` এবং production build-এর configuration হাতে-কলমে শিখব।

---
# M01.17 — TypeScript Compiler, `tsconfig.json`, Strict Mode & Build Configuration Deep Dive

এই লেসনে আমরা শিখব কীভাবে TypeScript compiler configure করতে হয়, compiler-এর error কেন আসে, `tsconfig.json`-এর প্রতিটি গুরুত্বপূর্ণ option কী কাজ করে এবং development code-কে production-ready JavaScript-এ compile করতে হয়।

আগের লেসনে আমরা `Promise`, `async/await`, API error handling এবং `unknown` error typing শিখেছি। এখন সেই code কীভাবে compile হবে, কোন ভুল compiler ধরবে এবং output কোথায় তৈরি হবে—সেগুলো শিখব।

এই লেসনের লক্ষ্য: শুধু `tsconfig.json` কপি করা নয়, বরং প্রতিটি configuration কেন ব্যবহার করছ তা বুঝতে পারা।

## 1. TypeScript compiler কীভাবে কাজ করে?

TypeScript browser বা Node.js-এ সরাসরি execute হয় না। সাধারণত TypeScript compiler (`tsc`) type checking করে এবং JavaScript output তৈরি করে।

`src/main.ts`

TypeScript source code

TypeScript Compiler — `tsc`

Type checking + JavaScript emit

`dist/main.js`

Compiled JavaScript

একটি গুরুত্বপূর্ণ বিষয়: TypeScript-এর type checking আর JavaScript তৈরি করা আলাদা কাজ। কিছু configuration-এ compiler error থাকা সত্ত্বেও output তৈরি হতে পারে। তাই production build-এ type error-কে failure হিসেবে ধরতে হবে।

## 2. Project setup যাচাই করো

আমরা আগের `typescript-course` project ব্যবহার করব। Terminal-এ project folder-এ গিয়ে চালাও:

```
node --version
npm --version
npx tsc --version
```

তারপর folder structure যাচাই করো:

```
typescript-course/
├── src/
│   ├── main.ts
│   ├── types/
│   ├── services/
│   └── utils/
├── package.json
└── tsconfig.json
```

যদি `tsconfig.json` না থাকে, তৈরি করো:

```
npx tsc --init
```

এই command একটি প্রাথমিক configuration তৈরি করে। TypeScript version অনুযায়ী generated file-এর option ও মন্তব্য ভিন্ন হতে পারে। আমরা প্রয়োজন অনুযায়ী সেটি পরিবর্তন করব।

## 3. `tsconfig.json` কী?

`tsconfig.json` হলো TypeScript compiler-এর configuration file। এখানে compiler-কে বলা হয়:

- কোন source file পরীক্ষা করবে।
- কোন JavaScript version target করবে।
- কোন module system ব্যবহার করবে।
- Type checking কতটা কঠোর হবে।
- Compiled output কোথায় রাখবে।
- কোন file বা directory বাদ দিতে হবে।

Configuration-এর একটি অংশ:

```
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "CommonJS",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

এটি আমাদের আগের সাধারণ Node.js/CommonJS course project-এর উদাহরণ। React/Vite বা Next.js project-এ একই configuration হুবহু ব্যবহার করবে না; সেখানে framework-এর build system অনুযায়ী option নির্বাচন করতে হয়।

## 4. `strict: true` — সবচেয়ে গুরুত্বপূর্ণ setting

```
{
  "compilerOptions": {
    "strict": true
  }
}
```

`strict: true` দিলে TypeScript-এর একাধিক strict type-checking option চালু হয়। এটি নতুন project-এর জন্য ভালো default, কারণ অনেক bug code run করার আগেই ধরতে পারে।

উদাহরণ:

```
function greet(name) {
  return "Hello " + name;
}
```

Strict checking-এর অধীনে `name` parameter-এ implicit `any`-এর জন্য error আসবে।

সঠিক code:

```
function greet(name: string): string {
  return "Hello " + name;
}

console.log(greet("Atiar"));
```

Output:

```
Hello Atiar
```

`strict: true` নিজে থেকে সব runtime error আটকায় না। এটি type system-এর মাধ্যমে সম্ভাব্য ভুলের অনেকগুলো ধরতে সাহায্য করে।

## 5. `noImplicitAny` — type অনুমান করা না গেলে error

```
{
  "compilerOptions": {
    "noImplicitAny": true
  }
}
```

এই option নিশ্চিত করে যে TypeScript কোনো variable বা parameter-এর type নির্ধারণ করতে না পারলে নীরবে `any` ব্যবহার না করে error দেবে।

ভুল উদাহরণ:

```
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

সঠিক উদাহরণ:

```
function calculateTotal(
  price: number,
  quantity: number
): number {
  return price * quantity;
}
```

এখানে return type-ও স্পষ্টভাবে দেওয়া হয়েছে। অনেক ক্ষেত্রে TypeScript return type infer করতে পারে, কিন্তু public API বা গুরুত্বপূর্ণ function-এ explicit return type code বোঝা সহজ করতে পারে।

`noImplicitAny` এবং `strict`-এর সম্পর্ক:

- `strict: true` হলে `noImplicitAny` চালু হয়।
- আলাদাভাবে `noImplicitAny: true` দিলেও এই নির্দিষ্ট check চালু হয়।
- `noImplicitAny: false` দিলে এই check বন্ধ হয়, কিন্তু অন্য strict checks চালু থাকতে পারে।

## 6. `strictNullChecks` — `null` ও `undefined` নিরাপদে handle করা

এটি বাস্তব project-এ খুব গুরুত্বপূর্ণ।

```
{
  "compilerOptions": {
    "strictNullChecks": true
  }
}
```

ধরো, কোনো product ID database-এ পাওয়া গেল না।

```
type Product = {
  id: number;
  name: string;
};

function findProduct(id: number): Product | undefined {
  const products: Product[] = [
    { id: 1, name: "Keyboard" },
    { id: 2, name: "Mouse" }
  ];

  return products.find((product) => product.id === id);
}
```

এখন:

```
const product = findProduct(10);

console.log(product.name);
```

Strict null checking চালু থাকলে TypeScript error দেখাবে, কারণ `product` হতে পারে `undefined`।

সঠিক পদ্ধতি:

```
const product = findProduct(10);

if (product) {
  console.log(product.name);
} else {
  console.log("Product not found");
}
```

এখানে `if` condition-এর পরে TypeScript বুঝতে পারে `product` আর `undefined` নয়।

আরেকটি পদ্ধতি:

```
console.log(product?.name);
```

Optional chaining ব্যবহার করলে `product` `undefined` হলে expression-এর ফলাফলও `undefined` হবে।

মনে রাখবে: `strictNullChecks` বন্ধ করলে অনেক সম্ভাব্য null-related bug compiler ধরতে পারবে না। তাই সাধারণত এটি চালু রাখবে।

## 7. `target` — কোন JavaScript version তৈরি হবে?

```
{
  "compilerOptions": {
    "target": "ES2022"
  }
}
```

`target` বলে দেয় TypeScript compiler কোন JavaScript language version-এর সঙ্গে সামঞ্জস্য রেখে output তৈরি করবে।

কিছু প্রচলিত target:

| Target   | সাধারণ অর্থ                           |
| -------- | ------------------------------------- |
| `ES5`    | পুরোনো JavaScript environment-এর জন্য |
| `ES2015` | ES6 language features-এর ভিত্তি       |
| `ES2020` | আধুনিক JavaScript features            |
| `ES2022` | আরও নতুন JavaScript features          |

উদাহরণ:

```
const userName = "Atiar";

const greet = (name: string): string => {
  return `Hello ${name}`;
};

console.log(greet(userName));
```

Compiler target অনুযায়ী কিছু syntax রূপান্তরিত হতে পারে। তবে `target` নিজে থেকে সব নতুন JavaScript API-কে পুরোনো environment-এ polyfill করে না।

যেমন `Promise`, `fetch` বা `Array.prototype.find`-এর মতো API ব্যবহার করতে হলে runtime support অথবা প্রয়োজনীয় polyfill লাগতে পারে।

কোন target নেবে?

- আধুনিক Node.js application: সাধারণত বর্তমান runtime সমর্থন করে এমন ES target।
- Browser application: তোমার supported browser এবং bundler-এর target অনুযায়ী।
- React/Vite/Next.js: framework-এর build tool-এর configuration-ও বিবেচনা করতে হবে।

## 8. `module` — import/export কীভাবে output-এ প্রকাশ পাবে?

আমরা TypeScript-এ লিখি:

```
import { formatPrice } from "./utils/formatPrice";

console.log(formatPrice(500));
```

কিন্তু JavaScript-এ module system-এর বিভিন্ন ধরন আছে।

### CommonJS

```
{
  "compilerOptions": {
    "module": "CommonJS"
  }
}
```

CommonJS output-এ import/export সাধারণত `require()` এবং `exports`-এর মতো syntax-এ রূপান্তরিত হয়।

### ES Modules

```
{
  "compilerOptions": {
    "module": "ESNext"
  }
}
```

এতে compiler ES module-এর `import` ও `export` syntax রেখে দিতে পারে। এরপর bundler বা runtime সেটি handle করতে পারে।

### Node.js-এর আধুনিক project

Node.js-এর native module system ব্যবহার করলে `NodeNext`-ও প্রচলিত:

```
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext"
  }
}
```

`NodeNext` ব্যবহার করলে `package.json`-এর `"type"` field, file extension এবং Node.js-এর module rules-এর সঙ্গে মিল রাখতে হয়।

মূল কথা: `module` নির্ধারণ করবে output-এর module system; আর `moduleResolution` নির্ধারণে সাহায্য করবে import করা module কোথায় এবং কীভাবে খুঁজে পাওয়া হবে।

## 9. `moduleResolution` — TypeScript module খুঁজে পাবে কীভাবে?

ধরো, তুমি লিখেছ:

```
import { ProductService } from "./services/ProductService";
```

TypeScript-কে খুঁজে বের করতে হবে এই import কোন file বা package-কে নির্দেশ করছে।

সেই নিয়ম নির্ধারণে `moduleResolution` সাহায্য করে।

কিছু প্রচলিত strategy:

- `"NodeNext"` — Node.js-এর আধুনিক ESM/CommonJS resolution rules-এর সঙ্গে সামঞ্জস্যপূর্ণ।
- `"Bundler"` — Vite-এর মতো bundler-ভিত্তিক application-এর জন্য উপযোগী; সাধারণত `module: "ESNext"` বা উপযুক্ত bundler-compatible module mode-এর সঙ্গে ব্যবহার করা হয়।
- `"Node"` — পুরোনো Node-style resolution; পুরোনো project-এ দেখা যায়।

### Node.js project-এর জন্য

```
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext"
  }
}
```

### Vite-ভিত্তিক application-এর জন্য

```
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "Bundler"
  }
}
```

এই snippet-গুলো configuration-এর অংশ, সম্পূর্ণ `tsconfig.json` নয়।

সতর্কতা: `module` ও `moduleResolution` আলাদা আলাদা করে বেছে নিলে mismatch হতে পারে। Project-এর runtime বা bundler অনুযায়ী উপযুক্ত জোড়া ব্যবহার করবে।

## 10. `rootDir` — source code কোথায়?

```
{
  "compilerOptions": {
    "rootDir": "src"
  }
}
```

`rootDir` হলো compiler-এর output structure নির্ধারণের জন্য source files-এর common root directory।

আমাদের project:

```
typescript-course/
├── src/
│   ├── main.ts
│   └── utils/
│       └── formatPrice.ts
└── tsconfig.json
```

এখানে `rootDir: "src"` দিলে `src`-এর ভেতরের structure বজায় রেখে output তৈরি করা সহজ হয়।

`rootDir` নিজে থেকে compiler-কে শুধু `src`-এর ফাইল compile করতে বলে না। কোন file compile হবে, সেটি `include`, `exclude`, `files` এবং import dependency-এর ওপরও নির্ভর করে।

## 11. `outDir` — compiled JavaScript কোথায় থাকবে?

```
{
  "compilerOptions": {
    "rootDir": "src",
    "outDir": "dist"
  }
}
```

যদি source file হয়:

```
src/main.ts
src/utils/formatPrice.ts
```

তাহলে compile হওয়ার পরে output সাধারণত হবে:

```
dist/main.js
dist/utils/formatPrice.js
```

Source ও build output আলাদা রাখার সুবিধা:

- Source code পরিষ্কার থাকে।
- Compiled JavaScript source directory-তে মিশে যায় না।
- Build output সহজে মুছে আবার তৈরি করা যায়।
- Production deployment-এ প্রয়োজনীয় artifact আলাদা করা যায়।

Compile করার command:

```
npx tsc
```

Output directory আগের build থেকে পরিষ্কার করতে চাইলে আগে `dist` মুছে তারপর build করতে পারো:

```
rm -rf dist
npx tsc
```

এটি Linux/macOS terminal command। `dist`-এ গুরুত্বপূর্ণ source file রাখবে না—এই command directory-এর সব content মুছে দেয়।

## 12. `include`, `exclude` ও `files`

এই তিনটি option compiler-কে কোন file বিবেচনা করতে হবে, তা নির্ধারণে সাহায্য করে।

### `include`

```
{
  "include": ["src"]
}
```

এটি `src` directory-এর TypeScript source files অন্তর্ভুক্ত করতে সাহায্য করে।

### `exclude`

```
{
  "exclude": ["node_modules", "dist"]
}
```

এই pattern-গুলো সাধারণত file discovery থেকে directory বাদ দেয়। তবে `exclude` কোনো file-কে নিশ্চিতভাবে বাদ দেয় না, যদি অন্য কোনো included file সেটিকে import করে।

### `files`

```
{
  "files": ["src/main.ts"]
}
```

এখানে নির্দিষ্ট file-টি root compilation input হিসেবে তালিকাভুক্ত করা হয়েছে। সেটি import করা dependency-ও compilation-এ যুক্ত হতে পারে।

সাধারণ project-এ `include` ও `exclude` যথেষ্ট হয়। `files` ব্যবহার করো যখন root input files স্পষ্টভাবে নির্দিষ্ট করতে চাও।

## 13. `noEmitOnError` — error থাকলে output তৈরি বন্ধ

এটি production build-এর জন্য গুরুত্বপূর্ণ option।

```
{
  "compilerOptions": {
    "noEmitOnError": true
  }
}
```

এটি `true` হলে compiler error থাকলে `tsc` নতুন output emit করবে না।

উদাহরণ:

```
const price: number = "expensive";

console.log(price);
```

এখানে `string`-কে `number` variable-এ assign করা হয়েছে। TypeScript error দেখাবে।

`noEmitOnError: true` থাকলে এই error থাকা অবস্থায় নতুন compiled output তৈরি হবে না। আগের build-এর `dist` file থাকলে সেটি অবশ্যই স্বয়ংক্রিয়ভাবে মুছে যাবে, এমন নয়। তাই পরিষ্কার build environment বা clean-build script ব্যবহার করা গুরুত্বপূর্ণ।

## 14. আরও কিছু দরকারি compiler option

| Option                             | কাজ                                                                           |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| `sourceMap`                        | JavaScript output-এর সঙ্গে source map তৈরি করে, debugging সহজ হয়              |
| `declaration`                      | `.d.ts` declaration files তৈরি করে                                            |
| `skipLibCheck`                     | dependency declaration files-এর type checking সীমিত করে, build দ্রুত হতে পারে |
| `noEmit`                           | compiler-কে JavaScript output তৈরি না করতে বলে                                |
| `incremental`                      | পরবর্তী type checking দ্রুত করার জন্য build information সংরক্ষণ করতে পারে     |
| `allowJs`                          | project-এ JavaScript source file-ও অন্তর্ভুক্ত করতে দেয়                       |
| `checkJs`                          | অন্তর্ভুক্ত JavaScript file-এ type checking চালাতে সাহায্য করে                |
| `forceConsistentCasingInFileNames` | import path-এর filename casing-এর অসঙ্গতি ধরতে সাহায্য করে                    |

কিছু গুরুত্বপূর্ণ পার্থক্য:

- `noEmit: true` সাধারণত Vite বা Next.js-এর মতো bundler-কে output তৈরির দায়িত্ব দিতে ব্যবহৃত হয়।
- `declaration: true` library বা reusable package তৈরি করার সময় বেশি দরকার হয়।
- `skipLibCheck: true` project-এর নিজের source code-এর type checking বন্ধ করে না।
- `sourceMap: true` debugging-এ সাহায্য করে, কিন্তু production source code প্রকাশ করবে কি না সেটি আলাদা deployment সিদ্ধান্ত।

## 15. Strict mode-এর আরও কিছু option

`strict: true`-এর অধীনে একাধিক check চালু হয়। এর মধ্যে গুরুত্বপূর্ণ কয়েকটি:

### `strictFunctionTypes`

Function parameter-এর type compatibility আরও কঠোরভাবে পরীক্ষা করে।

### `strictBindCallApply`

`bind`, `call`, ও `apply`-এর argument type যাচাইয়ে সাহায্য করে।

### `strictPropertyInitialization`

Class-এর property constructor বা declaration-এ initialize করা হয়েছে কি না, তা পরীক্ষা করে।

### `noImplicitThis`

কোনো জায়গায় `this`-এর type implicit `any` হয়ে গেলে error দেখায়।

### `useUnknownInCatchVariables`

`catch` block-এ error variable-কে `unknown` হিসেবে handle করতে উৎসাহিত করে; strict checking-এ এটি default হিসেবে সক্রিয় থাকে।

এগুলো আলাদাভাবে configure করা যায়। তবে `strict: true` ব্যবহার করলে সাধারণত প্রতিটি option আলাদাভাবে লিখতে হয় না।

## 16. হাতে-কলমে final `tsconfig.json`

আগের course-এর Node.js/CommonJS project-এর জন্য একটি practical configuration:

`tsconfig.json`

```
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "CommonJS",
    "moduleResolution": "Node",
    "rootDir": "src",
    "outDir": "dist",

    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,

    "noEmitOnError": true,
    "sourceMap": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

এই configuration-টি CommonJS course project-এর জন্য। যদি তোমার installed TypeScript version `Node` resolution strategy নিয়ে deprecation warning দেয়, অথবা project-টি native Node ESM হয়, তাহলে NodeNext configuration ব্যবহার করবে। Vite/Next.js project-এ framework-generated configuration অক্ষত রাখবে এবং প্রয়োজনীয় option সেই অনুযায়ী পরিবর্তন করবে।

### `package.json` scripts

```
{
  "scripts": {
    "dev": "tsx watch src/main.ts",
    "typecheck": "tsc --noEmit",
    "build": "tsc",
    "start": "node dist/main.js",
    "clean": "rm -rf dist"
  }
}
```

যদি `package.json`-এ আগে থেকেই `scripts` থাকে, সেগুলো প্রতিস্থাপন না করে প্রয়োজনীয় script-গুলো যোগ করবে।

তারপর একে একে চালাও:

```
npm run typecheck
npm run clean
npm run build
npm start
```

কোনো TypeScript error থাকলে `typecheck` ব্যর্থ হবে। `noEmitOnError`-এর কারণে `build` নতুন JavaScript emit করবে না। সফল build-এর পরে `dist/main.js` চালু হবে।

## 17. Production build workflow

1\. Source code

`src/**/*.ts`

2\. Type check

`npm run typecheck`

3\. Clean + build

`npm run clean` → `npm run build`

4\. Run compiled app

`npm start`

Production deployment-এর আগে নিশ্চিত করবে:

- Type checking সফল।
- Build সফল।
- Runtime version নির্বাচিত `target` ও module system-এর সঙ্গে সামঞ্জস্যপূর্ণ।
- প্রয়োজনীয় environment variables সেট করা আছে।
- API secrets source code-এ রাখা হয়নি।
- পুরোনো build artifact নতুন build-কে বিভ্রান্ত করছে না।

একটি গুরুত্বপূর্ণ সীমাবদ্ধতা: `tsc`-এর সফল build মানে application-এর সব runtime behavior সঠিক—এমন নয়। Unit tests, integration tests ও runtime validation-ও প্রয়োজন হতে পারে।

## 18. Practice tasks

### M01.17 Checklist

0/6

1\. Strict mode পরীক্ষা করো

strict true করে parameter type না দিয়ে একটি function লিখে compiler error দেখো।

2\. Null safety

findProduct() থেকে Product | undefined return করাও এবং strictNullChecks-এর error ঠিক করো।

3\. Output directory

rootDir src ও outDir dist ব্যবহার করে nested source file compile করো।

4\. Build error

একটি ইচ্ছাকৃত type error তৈরি করো; noEmitOnError true থাকলে কী হয় পরীক্ষা করো।

5\. Source map

sourceMap true করে dist-এ .js ও .js.map file তৈরি হচ্ছে কি না দেখো।

6\. Configuration comparison

তোমার course config-এর সঙ্গে Vite/Next.js-এর tsconfig তুলনা করে module ও moduleResolution বুঝিয়ে লেখো।

## 19. Final quiz

1\. \`strict: true\` কী করে?

শুধু JavaScript output তৈরি করে

একাধিক strict type-checking option চালু করে

সব runtime error বন্ধ করে

2\. \`strictNullChecks\`-এর প্রধান কাজ কী?

null ও undefined-এর ব্যবহার type-safe করা

JavaScript version নির্বাচন করা

Output directory তৈরি করা

3\. \`rootDir: 'src'\` কী বোঝায়?

শুধু src-এর file compile হবে, অন্য কোনো dependency নয়

Source file structure-এর root নির্ধারণ করে

Compiled file dist-এ রাখে

4\. \`outDir: 'dist'\` কী করে?

Compiled output-এর directory নির্ধারণ করে

Type checking বন্ধ করে

API response validate করে

5\. \`noEmitOnError: true\` হলে কী হয়?

Error থাকলেও নতুন output অবশ্যই তৈরি হয়

Compiler error থাকলে নতুন output emit হয় না

সব error ignore হয়

6\. Vite-এর মতো bundler project-এ কোন resolution strategy সাধারণত উপযোগী?

Bundler

শুধু NodeNext

শুধু Classic

উত্তর যাচাই করো

### আজকের lesson-এর সারাংশ

- `strict` ও `strictNullChecks` code-এর type safety বাড়ায়।
- `target` JavaScript output-এর language version নির্ধারণ করে।
- `module` ও `moduleResolution` import/export এবং module খোঁজার নিয়ম নিয়ন্ত্রণ করে।
- `rootDir` source structure-এর root নির্ধারণ করে; `outDir` compiled output-এর জায়গা নির্ধারণ করে।
- `noEmitOnError` compiler error থাকলে নতুন output তৈরি হওয়া বন্ধ করে।
- Production build সফল হওয়া গুরুত্বপূর্ণ, কিন্তু সেটিই সম্পূর্ণ correctness-এর নিশ্চয়তা নয়।

পরবর্তী লেসন হবে M01.18 — TypeScript DOM, Browser APIs, Events & Form Validation Deep Dive। সেখানে DOM element typing, event handling, `querySelector`, form validation, `HTMLInputElement`, এবং browser API-তে TypeScript ব্যবহারের নিয়ম শিখব।