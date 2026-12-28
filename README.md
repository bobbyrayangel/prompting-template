# My Prompting Template: a skill for Claude

This skill gives you a prompt template with blanks. You fill in the blanks, and Claude gets clear instructions for your task.

## What is in it

- **Blank template:** for most tasks that write, build, or plan something. It has sections for the main goal, context, audience, success criteria, accuracy, scope, constraints, output format, example, skills, process, LLM judge, and style.
- **Claude course example:** a full prompt that asks Claude to make a course about how to use Claude.

## Install the skill

Do these steps on a computer:

1. Download [my-prompting-template.zip](https://github.com/bobbyrayangel/prompting-template/raw/main/my-prompting-template.zip). Do not unzip it.
2. Go to [claude.ai/plugins](https://claude.ai/plugins).
3. Click **Add**, then **Upload plugin**. This button also accepts skill files.
4. Select the ZIP file.

If your Mac unzips the file for you, right-click the `my-prompting-template` folder and select **Compress**. Then upload the new ZIP file.

If you use Claude at work, your organization can block uploads. Ask your admin.

## Use the skill

Open a new chat and type one of these:

- `Send me my prompting template` gives you the blank template.
- `Send me my Claude course prompt` gives you the filled-in example.

Copy the template, replace each part in [BRACKETS], and send it to Claude. For a small task, delete the sections that you do not need.

## Use it without an install

Open [SKILL.md](my-prompting-template/SKILL.md), copy the text in the "Blank template" section, and paste it into a chat.

## Know these limits

- The LLM judge section needs a Claude chat that can start a subagent (a second Claude). If the chat cannot do that, the template tells Claude to check its own work.
- Claude can use only the skills that are installed in your account.
