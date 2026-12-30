# Hi
A code where you can turn notes and PDFs into a study quiz
import gradio as gr
from google import genai
from google.genai import types
from pydantic import BaseModel

client = genai.Client(api_key="YOUR_API_KEY")


# 1. Define the exact data structure we want Gemini to return
class Question(BaseModel):
  question: str
  options: list[str]
  correct_answer: str
  explanation: str


class Quiz(BaseModel):
  questions: list[Question]


MAX_QUESTIONS = 10


def create_quiz(notes, file_path, num_questions, difficulty):
  if not notes.strip() and not file_path:
    raise gr.Error("Please paste some notes OR upload a photo/PDF first!")

  prompt = f"""
    Create a {difficulty} level multiple-choice quiz with {int(num_questions)} questions based on the provided study material.
    Rules:
    - Each question must have exactly 4 options.
    - 'correct_answer' must match the exact text of one of the 4 options.
    - Write the quiz in the same language as the study material.
    """

  contents = [prompt]

  # Upload photo or PDF if provided
  if file_path:
    uploaded_file = client.files.upload(file=file_path)
    contents.append(uploaded_file)

  if notes.strip():
    contents.append(f"Study Notes:\n{notes}")

  # Force Gemini to return structured JSON matching our Quiz schema
  response = client.models.generate_content(
      model="gemini-2.5-flash",
      contents=contents,
      config=types.GenerateContentConfig(
          response_mime_type="application/json",
          response_schema=Quiz,
      ),
  )

  quiz_data = response.parsed
  updates = []

  # Update the UI radio buttons for each generated question
  for i in range(MAX_QUESTIONS):
    if i < len(quiz_data.questions):
      q = quiz_data.questions[i]
      updates.append(
          gr.update(
              visible=True,
              label=f"Q{i+1}: {q.question}",
              choices=q.options,
              value=None,
          )
      )
    else:
      updates.append(gr.update(visible=False, value=None))

  # Show the Submit button and clear any old score
  return [quiz_data, gr.update(visible=True), ""] + updates


def grade_quiz(quiz_data, *user_answers):
  if not quiz_data:
    return "Generate a quiz first!"

  score = 0
  total = len(quiz_data.questions)
  results_md = []

  for i, q in enumerate(quiz_data.questions):
    ans = user_answers[i]
    if ans == q.correct_answer:
      score += 1
      results_md.append(f"✅ **Q{i+1}: Correct!** ({ans})")
    else:
      results_md.append(
          f"❌ **Q{i+1}: Incorrect.** You picked: *{ans or 'Nothing'}* | Correct:"
          f" **{q.correct_answer}**\n   - *Why:* {q.explanation}"
      )

  header = f"## 🎯 Final Score: {score} / {total}\n\n"
  return header + "\n\n".join(results_md)


# 2. Build the interactive UI using Gradio Blocks
with gr.Blocks(theme=gr.themes.Soft()) as app:
  gr.Markdown("# 🧠 Interactive AI Notes-to-Quiz Generator")
  gr.Markdown(
      "Paste your notes or upload a photo/PDF (works in English, Korean, or"
      " Spanish)."
  )

  quiz_state = gr.State()

  with gr.Row():
    notes_input = gr.Textbox(
        lines=6,
        label="Option A: Paste Study Notes",
        placeholder="Paste text here...",
    )
    file_input = gr.File(
        label="Option B: Upload Photo or PDF of Notes",
        file_types=["image", ".pdf"],
    )

  with gr.Row():
    num_q = gr.Slider(
        minimum=3,
        maximum=MAX_QUESTIONS,
        value=5,
        step=1,
        label="Number of Questions",
    )
    diff = gr.Radio(
        ["Easy", "Medium", "Hard"], label="Difficulty", value="Medium"
    )

  generate_btn = gr.Button("✨ Generate Interactive Quiz", variant="primary")

  # Pre-create hidden radio button slots for up to 10 questions
  question_radios = []
  for i in range(MAX_QUESTIONS):
    r = gr.Radio(visible=False, interactive=True)
    question_radios.append(r)

  submit_btn = gr.Button(
      "✅ Submit & Grade Quiz", variant="secondary", visible=False
  )
  score_output = gr.Markdown()

  # Connect buttons to Python functions
  generate_btn.click(
      fn=create_quiz,
      inputs=[notes_input, file_input, num_q, diff],
      outputs=[quiz_state, submit_btn, score_output] + question_radios,
  )

  submit_btn.click(
      fn=grade_quiz, inputs=[quiz_state] + question_radios, outputs=score_output
  )

app.launch(share=True)


