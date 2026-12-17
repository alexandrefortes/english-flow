# English Flow

Study grammar, practice a workplace conversation, or review your notebook. Both editions use the same wiki and source IDs.

## Continue a course

Select `@english-flow` and ask ?Let's continue our course.? English Flow checks the last task before it starts a lesson. You can still use the notebook, grammar lessons and workplace practice without a course.

Keep one private folder for each learner. Keep this folder outside the plugin and the source repository. Use UTF-8 Markdown for these files.

| File | Contents |
| --- | --- |
| `english-flow-course.md` | Teacher, topics, lesson history folder and teaching preferences |
| `curriculum.md` | Objectives and criteria for each unit |
| `progress.md` | A **Next session** section with one task and a link to the last lesson |
| `learning-profile.md` | Skills, evidence and criteria for independent use |
| `review-queue.md` | Due tasks and review intervals |

Keep saved lessons in the `notebook` subfolder. Use relative links for lesson records. Share the plugin package only. Each learner keeps their own files.

- **Local Codex** ? Use the `English Flow` folder in your home directory. For a different location, put the absolute course folder path on one line in `~/English Flow/course-folder.txt`. An explicit `ENGLISH_FLOW_NOTEBOOK_DIR` takes priority. Its parent is the course folder. Restart Codex after a change. Open the course folder as your workspace to record progress.
- **ChatGPT Work** ? Give the private Drive folder link in your project instructions. Without a link, the skill searches your own Drive files for `english-flow-course.md`. Select the course if it finds several.
- **Both editions** ? Sync the same private course folder. Let each change sync before you switch devices. Check **Next session** after a lesson.

## Install in ChatGPT Work in a browser

1. Download `english-flow-work-0.8.0.zip` and keep it intact. GitHub's **Source code (zip)** is a copy of the repository. [Download the Work ZIP](https://github.com/alexandrefortes/english-flow/releases/download/v0.8.0/english-flow-work-0.8.0.zip)
2. Open **Plugins** in ChatGPT on the web. Open **New plugin**. In a managed workspace, an administrator with upload permission can select **Plugins → Add → Upload plugin** in the Admin console. [ChatGPT plugin installation](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
3. Drop the Work ZIP into the dialog or click the upload link to select it. Select **Add plugin**. Select **Install plugin** if prompted. For an existing manual upload, use **Upload new version** in the plugin details when available.
4. The Work plugin uses the official **Google Drive** app for the notebook. If ChatGPT asks you to connect Drive, select the account that holds your notes. Saving requires permission to upload files to the notebook folder. [Google Drive setup](https://help.openai.com/en/articles/10929079-google-drive-app-and-setup-in-chatgpt)
5. Start a **Work** cloud chat in your browser or on Android. Select `@english-flow` and ask “How can I ask for more time to finish a report?”

The first wiki search in a new cache downloads about 206 MB to the Work computer. Allow about 2 GB there for the restored wiki and index. The cache can change between chats. Your notebook stays in `My Drive/English Flow/notebook` or the Drive folder you specify.

## Install in local Codex

Use Git, a Codex CLI with plugin support, and Python 3.11 or later. Run both commands at the root of the repository checkout.

```sh
codex plugin marketplace add .
codex plugin add english-flow@english-flow-local
```

Select `@english-flow` in a local chat. The local plugin includes the text wiki. Allow about 2 GB for the restored files and index. The local wiki and notebook work offline. The default notebook is `English Flow/notebook` in your home folder.

## Use the wiki and notebook

Ask “Show me a verified example” to read a passage in context. The wiki includes messages, transcripts, attachment records, and study pages. The source ID opens the passage again. Links to the publishers identify the original articles and conversations. Original screenshots, attachment files, and collection exports stay on the maintainer's collection computer.

Ask “Save this example in my notebook” to keep a reference. Ask “Open my notebook” to review it. To use one notebook across devices, sync your Drive notebook folder to the PC and make it available offline. Set `ENGLISH_FLOW_NOTEBOOK_DIR` to that local path before you start Codex.

English Flow starts in English. Ask “Explain in Portuguese” to change the language of explanations and feedback. Examples, model answers, and speaking practice stay in English.

## Credits and license

Doist published the images used in the transcripts. Members of the Zulip community wrote the public messages. The wiki records the source for each example. [Doist](https://www.todoist.com/inspiration/remote-team-communication-tools) · [Zulip community](https://chat.zulip.org/)

The original software uses the PolyForm Noncommercial License 1.0.0. Include the license text or its URL and the required notice with each copy you distribute. The source publications retain their own terms. The local plugin includes PyYAML 6.0.3 and its MIT license in `lib/pyyaml.zip`. [Project license](https://polyformproject.org/licenses/noncommercial/1.0.0) · [PyYAML](https://pypi.org/project/PyYAML/6.0.3/)

Required Notice: Original project: English Flow (https://github.com/alexandrefortes/english-flow).
