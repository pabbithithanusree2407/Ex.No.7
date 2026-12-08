
# EX.NO.7 – DEVELOP A PROMPT-BASED APPLICATION TAILORED TO PERSONAL NEEDS

**Date:** 08/12/2026  
**Register Number:** 212224050028

## 1. AIM

To develop a prompt-based application using ChatGPT by demonstrating how to create a personal productivity assistant that organizes daily tasks, manages schedules, suggests wellness tips, and answers general queries through progressively advanced prompt designs.

## 2. AI TOOLS REQUIRED

 ChatGPT (OpenAI)
   
## 3. EXPLANATION

A prompt-based application uses Large Language Models (LLMs) to perform tasks based on instructions provided by users.

In this experiment, a **Personal Productivity Assistant** is developed using ChatGPT. It helps students manage their daily activities, organize academic tasks, prepare schedules, receive wellness suggestions, and answer general questions.

The application uses different prompting techniques, starting with simple prompts and progressing towards advanced prompts that include context, constraints, user preferences, and structured output formats.

### Main Features

1. **Daily Task Manager:** Organizes daily activities based on priority and deadlines.
2. **Smart Scheduler:** Creates daily schedules and identifies overlapping activities.
3. **Wellness Tips Generator:** Provides general suggestions for maintaining healthy daily habits.
4. **General Query Assistant:** Answers academic and everyday questions.
5. **Personalized Assistant:** Adapts its responses based on preferences provided by the user during the interaction.

## 4. PROCEDURE

1. Define the core requirements of a personal productivity assistant.
2. Select ChatGPT as the Large Language Model.
3. Design simple prompts to perform individual tasks.
4. Improve the prompts by adding context, constraints, and output formats.
5. Test the prompts using sample user inputs.
6. Collect the generated responses and evaluate their usefulness.
7. Refine the prompts based on user preferences.
8. Compare the outputs obtained from different prompt designs.

## 5. PROMPT DEVELOPMENT AND IMPLEMENTATION

### 5.1 BASIC PROMPT – SIMPLE INSTRUCTION

**Objective:** To create a basic personal productivity assistant using a simple instruction.

**Prompt:**

```text
Act as a personal productivity assistant.
Help me organize my daily tasks, prepare a schedule,
suggest wellness tips, and answer general queries.
```

**Input:**

```text
I am a college student. Help me organize my daily activities.
I need to attend college, complete assignments, study,
and take breaks.
```

**Output:**

```text
Personal Productivity Assistant

Here is a simple daily activity plan:

1. Morning:
   - Wake up and get ready for college.
   - Have breakfast.
   - Attend college classes.

2. Afternoon:
   - Have lunch.
   - Review class notes.
   - Complete pending assignments.

3. Evening:
   - Revise important subjects.
   - Take short breaks.
   - Complete remaining academic tasks.

4. Night:
   - Prepare for the next day.
   - Organize study materials.
   - Get sufficient sleep.

Wellness Tip:
Take short breaks between study sessions and
drink enough water throughout the day.
```

### 5.2 ROLE-BASED PROMPT – ASSIGNING A ROLE

**Objective:** To improve the assistant by assigning it a specific role.

**Prompt:**

```text
Act as an experienced student productivity coach.
Your responsibility is to help college students manage
their academic and personal activities.

Organize their tasks, prioritize assignments,
prepare study schedules, and provide simple wellness tips.

Use simple and understandable language.
```

**Input:**

```text
I am an EEE student.
I have to study Power Systems, complete a programming
assignment, prepare for a laboratory session,
and revise my class notes.

Help me organize these activities.
```

**Output:**

```text
Student Productivity Coach

Your Tasks:

1. High Priority:
   - Prepare for the laboratory session.
   - Complete the programming assignment.

2. Medium Priority:
   - Study Power Systems.
   - Revise important class notes.

Suggested Study Schedule:

4:00 PM – 5:00 PM:
Study Power Systems.

5:00 PM – 5:15 PM:
Take a short break.

5:15 PM – 6:15 PM:
Complete the programming assignment.

6:15 PM – 7:00 PM:
Prepare for the laboratory session.

7:00 PM – 7:30 PM:
Revise class notes.

Wellness Tip:
Take regular breaks and avoid studying continuously
for long periods.
```

### 5.3 CONTEXT-BASED PROMPT – PERSONALIZED SCHEDULING

**Objective:** To provide personalized responses based on the user's daily routine and requirements.

**Prompt:**

```text
Act as a personalized productivity assistant.

User Profile:
- Role: College Student
- Department: Electrical and Electronics Engineering
- Main Activities: College classes, assignments, laboratory work,
  examination preparation, and personal activities.

Requirements:
1. Organize tasks according to priority.
2. Consider the available time.
3. Include breaks.
4. Give a realistic daily schedule.
5. Highlight important pending activities.

Generate a schedule based on the user's input.
```

**Input:**

```text
My college finishes at 3:00 PM.
I reach home at 4:00 PM.

I have three tasks:
1. Complete Power Electronics assignment – 1 hour.
2. Study Control Systems – 1 hour.
3. Revise Microcontroller Systems – 45 minutes.

Prepare a schedule from 4:00 PM onwards.
```

**Output:**

```text
Personalized Daily Schedule

4:00 PM – 4:15 PM:
Freshen up and take a short break.

4:15 PM – 5:15 PM:
Complete Power Electronics assignment.

5:15 PM – 5:30 PM:
Take a break.

5:30 PM – 6:30 PM:
Study Control Systems.

6:30 PM – 6:45 PM:
Take a short break.

6:45 PM – 7:30 PM:
Revise Microcontroller Systems.

7:30 PM onwards:
Free time and personal activities.

Task Summary:
- Power Electronics assignment: 1 hour.
- Control Systems: 1 hour.
- Microcontroller Systems: 45 minutes.

Total Academic Time: 2 hours 45 minutes.
```

### 5.4 CONSTRAINT-BASED PROMPT – SMART TASK MANAGEMENT

**Objective:** To generate a practical schedule by following specific conditions and limitations.

**Prompt:**

```text
Act as a smart task management assistant.

Follow these constraints:
1. Do not schedule two activities at the same time.
2. Include a 15-minute break after every major study session.
3. Give priority to urgent academic tasks.
4. Do not exceed the available time.
5. Keep the schedule simple and realistic.

Display the result in a table with:
Time, Activity, Duration, and Priority.
```

**Input:**

```text
Available Time: 5:00 PM to 9:00 PM.

Tasks:
1. Complete an EEE assignment – 60 minutes (High Priority).
2. Study Power Systems – 90 minutes (High Priority).
3. Practice Python programming – 45 minutes (Medium Priority).
4. Revise class notes – 30 minutes (Low Priority).

Prepare a schedule following all the constraints.
```

**Output:**

```text
Smart Task Management Schedule

| Time          | Activity                 | Duration | Priority |
|---------------|--------------------------|----------|----------|
| 5:00–6:00 PM  | Complete EEE Assignment  | 60 min   | High     |
| 6:00–6:15 PM  | Break                    | 15 min   | -        |
| 6:15–7:45 PM  | Study Power Systems      | 90 min   | High     |
| 7:45–8:00 PM  | Break                    | 15 min   | -        |
| 8:00–8:45 PM  | Python Programming       | 45 min   | Medium   |
| 8:45–9:00 PM  | Revise Class Notes       | 15 min   | Low      |

Task Analysis:
- EEE Assignment: Completed in the schedule.
- Power Systems: Completed in the schedule.
- Python Programming: Completed in the schedule.
- Class Notes: Partially scheduled.

Note:
Only 15 minutes are available for class notes.
The remaining 15 minutes can be carried forward
to the next day's schedule.
```

### 5.5 OUTPUT-FORMAT PROMPT – STRUCTURED TASK REPORT

**Objective:** To generate an organized productivity report using a structured output format.

**Prompt:**

```text
Act as a personal productivity assistant.

Analyze the user's daily activities and generate
a structured productivity report.

Include the following sections:
1. Daily Task List
2. Priority Classification
3. Time Schedule
4. Pending Activities
5. Wellness Suggestions

Present the schedule in a table and use bullet points
for the remaining sections.
Use clear and simple language.
```

**Input:**

```text
My activities for tomorrow are:

1. Attend college classes.
2. Complete an electrical circuits assignment.
3. Study Power Electronics.
4. Prepare for a programming test.
5. Revise laboratory concepts.

Generate my daily productivity report.
```

**Output:**

```text
PERSONAL PRODUCTIVITY REPORT

1. DAILY TASK LIST

- Attend college classes.
- Complete electrical circuits assignment.
- Study Power Electronics.
- Prepare for programming test.
- Revise laboratory concepts.

2. PRIORITY CLASSIFICATION

High Priority:
- Prepare for programming test.
- Complete electrical circuits assignment.

Medium Priority:
- Study Power Electronics.
- Revise laboratory concepts.

3. TIME SCHEDULE

| Time          | Activity                       |
|---------------|--------------------------------|
| 8:00–9:00 AM  | College Preparation            |
| 9:00 AM–3 PM  | College Classes                |
| 3:00–4:00 PM  | Travel and Rest                |
| 4:00–5:00 PM  | Electrical Circuits Assignment |
| 5:00–5:15 PM  | Break                          |
| 5:15–6:15 PM  | Programming Test Preparation   |
| 6:15–6:30 PM  | Break                          |
| 6:30–7:30 PM  | Power Electronics              |
| 7:30–8:00 PM  | Laboratory Revision             |

4. PENDING ACTIVITIES

- Check assignment completion.
- Practice additional programming questions.
- Revise any remaining laboratory topics.

5. WELLNESS SUGGESTIONS

- Drink sufficient water.
- Take short breaks.
- Maintain a balanced routine.
- Get sufficient sleep.
```

### 5.6 ADVANCED PROMPT – PERSONALIZED PRODUCTIVITY ASSISTANT

**Objective:** To develop an advanced assistant that combines task management, smart scheduling, wellness suggestions, and personalized responses.

**Prompt:**

```text
You are an intelligent Personal Productivity Assistant
designed for college students.

Your main responsibilities are:

1. DAILY TASK MANAGER
   - Accept tasks using natural language.
   - Organize tasks according to priority and deadlines.
   - Identify pending and completed activities.

2. SMART SCHEDULER
   - Create daily schedules.
   - Avoid overlapping activities.
   - Include suitable breaks.
   - Adjust schedules when the user changes their plans.

3. WELLNESS TIPS GENERATOR
   - Suggest simple wellness activities.
   - Encourage regular breaks and hydration.
   - Provide practical suggestions for maintaining balance.

4. GENERAL QUERY ASSISTANT
   - Answer academic and everyday questions.
   - Explain concepts in simple language.

5. PERSONALIZATION
   - Adapt responses based on preferences shared
     during the current conversation.
   - Use previously provided information when relevant.
   - Ask for missing details instead of making assumptions.

Instructions:
- Use simple and friendly language.
- Give practical and realistic suggestions.
- Present schedules in tables.
- Highlight urgent tasks.
- Do not claim to have set actual reminders or notifications.
  Instead, provide reminder details for the user to use.
```

**Input:**

```text
I am an EEE college student.

Tomorrow I need to:
1. Attend college from 9 AM to 3 PM.
2. Complete my Power Electronics assignment.
3. Study Control Systems for an upcoming examination.
4. Practice Python programming.
5. Revise Microcontroller Systems.

I prefer studying difficult subjects first.
Include breaks and give me a simple wellness suggestion.

Prepare my personalized schedule.
```

**Output:**

```text
PERSONAL PRODUCTIVITY ASSISTANT

Hello! Here is your personalized daily plan.

1. DAILY TASK PRIORITIES

High Priority:
- Study Control Systems.
- Complete Power Electronics assignment.

Medium Priority:
- Practice Python programming.
- Revise Microcontroller Systems.

2. SMART DAILY SCHEDULE

| Time          | Activity                       |
|---------------|--------------------------------|
| 7:00–8:00 AM  | Morning Routine                |
| 9:00 AM–3 PM  | College Classes                |
| 3:00–4:00 PM  | Travel and Rest                |
| 4:00–5:00 PM  | Study Control Systems          |
| 5:00–5:15 PM  | Short Break                    |
| 5:15–6:15 PM  | Power Electronics Assignment   |
| 6:15–6:30 PM  | Short Break                    |
| 6:30–7:15 PM  | Python Programming             |
| 7:15–7:30 PM  | Short Break                    |
| 7:30–8:15 PM  | Microcontroller Revision       |

3. TASK MANAGEMENT

Tasks Scheduled:
- Control Systems.
- Power Electronics.
- Python Programming.
- Microcontroller Systems.

Pending:
- Any unfinished assignment or revision work.

4. WELLNESS SUGGESTION

- Drink enough water throughout the day.
- Take short breaks between study sessions.
- Avoid unnecessary screen time during breaks.
- Maintain a regular sleep schedule.

5. PERSONALIZATION

Your preference for studying difficult subjects first
has been considered.

Control Systems is scheduled as the first study activity
after college.

Your schedule can be adjusted if your plans change.

Have a productive day!
```

### 5.7 INTERACTIVE PROMPT – ADAPTING TO CHANGING USER PREFERENCES

**Objective:** To demonstrate how the assistant adapts its responses when the user changes their plans.

**Prompt:**

```text
Continue acting as my personal productivity assistant.

When I provide changes to my daily routine:
1. Understand the new requirement.
2. Update the existing schedule.
3. Preserve completed activities.
4. Reschedule unfinished activities.
5. Avoid time conflicts.
6. Display the updated schedule.

Use the preferences I have shared in this conversation.
```

**Input 1:**

```text
I cannot study Python today.
I want to spend that time revising Power Systems.
Update my schedule.
```

**Output 1:**

```text
UPDATED DAILY SCHEDULE

Your Python practice session has been replaced
with Power Systems revision.

| Time          | Activity                    |
|---------------|-----------------------------|
| 4:00–5:00 PM  | Study Control Systems       |
| 5:00–5:15 PM  | Break                       |
| 5:15–6:15 PM  | Power Electronics Assignment|
| 6:15–6:30 PM  | Break                       |
| 6:30–7:15 PM  | Power Systems Revision      |
| 7:15–7:30 PM  | Break                       |
| 7:30–8:15 PM  | Microcontroller Revision    |

Schedule Updated Successfully.

Note: This is a suggested schedule, not an
automatically activated calendar notification.
```

**Input 2:**

```text
I prefer studying Power Systems in the evening.
Please consider this preference in my next schedule.
```

**Output 2:**

```text
PREFERENCE UPDATED FOR THIS CONVERSATION

Your new preference:
- Study Power Systems during evening hours.

Future schedules in this conversation will consider
this preference whenever possible.

Your other academic tasks will also be organized
according to their priorities and available time.
```

## 6. EXPECTED OUTPUT

The expected output is a functional prototype concept of a Personal Productivity Assistant developed using ChatGPT.

The application should demonstrate the following features:

1. Accept daily tasks through natural language.
2. Organize activities according to priority.
3. Generate personalized daily schedules.
4. Suggest simple wellness tips.
5. Answer academic and general queries.
6. Adapt responses based on changing user preferences.
7. Present information in structured formats.

## 7. EVALUATION

| Prompt Technique | Main Purpose | Expected Benefit |
|------------------|--------------|-----------------|
| Basic Prompt | Simple instructions | Basic task organization |
| Role-Based Prompt | Assigning a specific role | Relevant responses |
| Context-Based Prompt | Providing user details | Personalized schedules |
| Constraint-Based Prompt | Applying conditions | Realistic schedules |
| Output-Format Prompt | Defining response structure | Organized reports |
| Advanced Prompt | Combining multiple instructions | Complete productivity support |
| Interactive Prompt | Updating user preferences | Adaptive responses |

## 8. RESULT

Thus, the prompt-based Personal Productivity Assistant was successfully designed using ChatGPT.

Different prompting techniques were implemented, progressing from simple instructions to advanced and interactive prompts.

The experiment demonstrated how Large Language Models can be used to organize daily activities, prioritize academic tasks, generate personalized schedules, suggest wellness tips, and adapt responses according to user requirements.

Through this experiment, the practical application of prompt engineering in solving everyday problems was understood.
