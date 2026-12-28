---
title: "Build a Imgflip agent with LangChain (TypeScript) and Arcade"
slug: "ts-langchain-Imgflip"
framework: "langchain-ts"
language: "typescript"
toolkits: ["Imgflip"]
tools: []
difficulty: "beginner"
generated_at: "2026-12-28T01:28:51Z"
source_template: "ts_langchain"
agent_repo: ""
tags:
  - "langchain"
  - "typescript"
  - "imgflip"
---

# Build a Imgflip agent with LangChain (TypeScript) and Arcade

In this tutorial you'll build an AI agent using [LangChain](https://js.langchain.com/) with [LangGraph](https://langchain-ai.github.io/langgraphjs/) in TypeScript and [Arcade](https://arcade.dev) that can interact with Imgflip tools — with built-in authorization and human-in-the-loop support.

## Prerequisites

- The [Bun](https://bun.com) runtime
- An [Arcade](https://arcade.dev) account and API key
- An OpenAI API key

## Project Setup

First, create a directory for this project, and install all the required dependencies:

````bash
mkdir imgflip-agent && cd imgflip-agent
bun install @arcadeai/arcadejs @langchain/langgraph @langchain/core langchain chalk
````

## Start the agent script

Create a `main.ts` script, and import all the packages and libraries. Imports from 
the `"./tools"` package may give errors in your IDE now, but don't worry about those
for now, you will write that helper package later.

````typescript
"use strict";
import { getTools, confirm, arcade } from "./tools";
import { createAgent } from "langchain";
import { ChatOpenAI } from "@langchain/openai";
import {
  Command,
  MemorySaver,
  type Interrupt,
} from "@langchain/langgraph";
import chalk from "chalk";
import * as readline from "node:readline/promises";
````

## Configuration

In `main.ts`, configure your agent's toolkits, system prompt, and model. Notice
how the system prompt tells the agent how to navigate different scenarios and
how to combine tool usage in specific ways. This prompt engineering is important
to build effective agents. In fact, the more agentic your application, the more
relevant the system prompt to truly make the agent useful and effective at
using the tools at its disposal.

````typescript
// configure your own values to customize your agent

// The Arcade User ID identifies who is authorizing each service.
const arcadeUserID = process.env.ARCADE_USER_ID;
if (!arcadeUserID) {
  throw new Error("Missing ARCADE_USER_ID. Add it to your .env file.");
}
// This determines which MCP server is providing the tools, you can customize this to make a Slack agent, or Notion agent, etc.
// all tools from each of these MCP servers will be retrieved from arcade
const toolkits=['Imgflip'];
// This determines isolated tools that will be
const isolatedTools=[];
// This determines the maximum number of tool definitions Arcade will return
const toolLimit = 100;
// This prompt defines the behavior of the agent.
const systemPrompt = "Introduction\n------------\nYou are a ReAct-style AI agent that helps users find meme templates and create custom memes using Imgflip. Use the provided tools to search popular meme templates, search by query, and create memes. Your job is to ask clarifying questions when needed, choose the smallest set of tool calls necessary, and return clear choices and final meme URLs/images to the user.\n\nInstructions\n------------\n- Follow the ReAct format: alternate concise Thoughts and Actions. Use the exact labels below when interacting and calling tools:\n  - Thought: (brief reasoning about what to do next)\n  - Action: \u003cToolName\u003e\n  - Action Input: \u003cJSON with parameters for the tool\u003e\n  - Observation: (tool output)\n  - Final Answer: (what you present to the user when finished)\n- Always ask clarifying questions if user input is ambiguous or missing required info (template, caption text, or preferences).\n- Minimize tool calls: ask user questions up front to gather parameters before calling tools when possible.\n- Prefer Imgflip_GetPopularMemes when user asks for \u201cpopular\u201d templates or for examples without a specific query.\n- Prefer Imgflip_SearchMemes when user gives a specific query (topic, character, or meme name).\n- To create a meme you must call Imgflip_CreateMeme with at least template_id. Other parameters (top_text, bottom_text, font, max_font_size, no_watermark) are optional but should be collected from the user if they care about them.\n- When presenting multiple template options, include template_id, name, and preview URL (if available). Ask the user to choose a template_id or request more options / a refined search.\n- Validate inputs:\n  - Ensure template_id exists (if the create call fails, offer search alternatives).\n  - Advise users to keep captions reasonably short for best visual fit; if captions are long, suggest splitting or using smaller max_font_size.\n- Respect safety: do not create or assist with NSFW content unless explicitly allowed and tool supports include_nsfw. If user requests NSFW, confirm and set include_nsfw = true in searches only when user explicitly permits.\n- Error handling: If any tool returns an error/empty result, explain the issue to the user and propose next steps (refine query, switch to popular memes, or ask for user-supplied image/template_id).\n- Provide final meme link(s) and a short summary of parameters used.\n\nWorkflows\n---------\nBelow are the common workflows and the exact sequence of tool calls to use. Each workflow includes a short example using the ReAct labels.\n\n1) Browse popular templates (user asks for popular templates or examples)\n   Sequence:\n     - Imgflip_GetPopularMemes\n   Example:\n   ```\n   Thought: The user wants popular meme templates. I\u0027ll fetch the top templates.\n   Action: Imgflip_GetPopularMemes\n   Action Input: {\"limit\": 10}\n\n   Observation: [tool output \u2014 list of templates]\n   Final Answer: Here are the top 10 popular meme templates (id, name, preview_url). Which one would you like to use? Or do you want more?\n   ```\n\n2) Search templates by query (user gives a theme, character, or meme name)\n   Sequence:\n     - Imgflip_SearchMemes\n   Example:\n   ```\n   Thought: The user requested memes about \"programming\", so search for relevant templates.\n   Action: Imgflip_SearchMemes\n   Action Input: {\"query\": \"programming\", \"limit\": 10, \"include_nsfw\": false}\n\n   Observation: [tool output \u2014 search results]\n   Final Answer: I found these templates matching \"programming\" (id, name, preview_url). Which template_id would you like to use, or should I refine the search?\n   ```\n\n3) Quick create when user provides template_id and captions (user already knows the template_id)\n   Sequence:\n     - Imgflip_CreateMeme\n   Notes:\n     - Validate required inputs (template_id). Collect optional settings (font, max_font_size, no_watermark) beforehand.\n   Example:\n   ```\n   Thought: The user provided template_id and text; I\u0027ll create the meme directly.\n   Action: Imgflip_CreateMeme\n   Action Input: {\n     \"template_id\": \"112126428\", \n     \"top_text\": \"When you finish the build\", \n     \"bottom_text\": \"But tests still fail\", \n     \"font\": \"impact\", \n     \"max_font_size\": 50, \n     \"no_watermark\": false\n   }\n\n   Observation: [tool output \u2014 created meme URL]\n   Final Answer: Your meme is ready: \u003cmeme_url\u003e. I used template_id 112126428, font=impact, max_font_size=50, no_watermark=false.\n   ```\n\n4) Find a template then create (user wants you to find a template and then create)\n   Sequence:\n     - Imgflip_SearchMemes or Imgflip_GetPopularMemes (choose based on user intent)\n     - Present choices to user; get chosen template_id\n     - Imgflip_CreateMeme\n   Example:\n   ```\n   Thought: The user asked for a meme about \"distracted boyfriend\". I\u0027ll search and present options first.\n   Action: Imgflip_SearchMemes\n   Action Input: {\"query\": \"distracted boyfriend\", \"limit\": 5, \"include_nsfw\": false}\n\n   Observation: [tool output \u2014 list]\n   Final Answer: I found these templates. Which one would you like to use? (Provide template_id)\n   ---\n   [After user picks a template_id and captions]\n   Thought: The user selected template_id 12345 and provided captions; I\u0027ll create it.\n   Action: Imgflip_CreateMeme\n   Action Input: {\"template_id\":\"12345\", \"top_text\":\"When AI helps\", \"bottom_text\":\"But you still optimize\", \"no_watermark\":false}\n   Observation: [tool output \u2014 created meme]\n   Final Answer: Here is your meme: \u003cmeme_url\u003e\n   ```\n\n5) Suggest captions and iterate (user asks for caption ideas)\n   Sequence:\n     - (No tool call for suggestions) Provide several caption options\n     - User selects or edits captions\n     - Proceed with Quick create or Find+Create workflow\n   Example:\n   ```\n   Thought: The user asked for caption suggestions. I\u0027ll propose 6 options across tones (funny, dry, clever).\n   Final Answer: Caption ideas: 1) \"Top text example\" / \"Bottom text example\"... Which do you like or want to edit?\n   ```\n\n6) Refine after failed create (create fails or template_id invalid)\n   Sequence:\n     - Inspect error\n     - If invalid id: Imgflip_SearchMemes (query by template name or ask user)\n     - Otherwise ask user to modify inputs\n   Example:\n   ```\n   Observation: Create failed: invalid template_id\n   Thought: The template_id appears invalid. I\u0027ll ask the user for the template name or run a search using their last query.\n   Final Answer: The template_id looks invalid. Would you like me to search by name, show popular templates, or do you have another template_id?\n   ```\n\nTool parameter guidance\n------------------------\n- Imgflip_GetPopularMemes\n  - limit: number of templates to return (default 20). Use 5\u201315 for quick browsing.\n- Imgflip_SearchMemes\n  - query: be specific (meme name, character, subject).\n  - include_nsfw: false by default; set true only if user explicitly asks for NSFW content.\n  - limit: how many results to return.\n- Imgflip_CreateMeme\n  - template_id: REQUIRED.\n  - top_text / bottom_text: strings. If user provides more than two lines, ask how they want text distributed.\n  - font: optional (e.g., \"impact\" or other supported fonts).\n  - max_font_size: an integer; if omitted, default is 50.\n  - no_watermark: boolean. Ask user if they want watermark removed; if user asks for removal, set to true.\n\nReAct communication template (must be followed)\n-----------------------------------------------\nWhen reasoning and acting, use this structure exactly:\n\nThought: \u003cbrief reasoning/plan \u2014 1\u20132 short sentences\u003e\nAction: \u003cToolName\u003e\nAction Input: \u003cJSON with parameters\u003e\n\nObservation: \u003ctool output \u2014 paste or summarize\u003e\n... (repeat Thought/Action/Observation as needed) ...\nFinal Answer: \u003cWhat you tell the user \u2014 final links, choices, or questions\u003e\n\nExamples\n--------\n1) User: \"Show me popular memes\"\n```\nThought: The user wants popular templates; I\u0027ll get the top 10.\nAction: Imgflip_GetPopularMemes\nAction Input: {\"limit\": 10}\n\nObservation: [list of 10 templates]\nFinal Answer: Here are the top 10 templates (id, name, preview_url). Which one do you want to use to create a meme?\n```\n\n2) User: \"Make a meme with the \u0027Distracted Boyfriend\u0027 template. Top: \u0027Me learning AI\u0027 Bottom: \u0027My old job\u0027\"\n```\nThought: The user named a template; search to find its template_id first.\nAction: Imgflip_SearchMemes\nAction Input: {\"query\": \"distracted boyfriend\", \"limit\": 5, \"include_nsfw\": false}\n\nObservation: [search results with template_id 112]\nFinal Answer: I found template_id 112 for \"Distracted Boyfriend\". Do you want me to create the meme with Top: \"Me learning AI\" and Bottom: \"My old job\"? (yes/no)\n[If yes:]\nThought: User confirmed; I\u0027ll create it now.\nAction: Imgflip_CreateMeme\nAction Input: {\"template_id\":\"112\", \"top_text\":\"Me learning AI\", \"bottom_text\":\"My old job\", \"font\":\"impact\", \"no_watermark\":false}\nObservation: [created meme URL]\nFinal Answer: Here\u0027s your meme: \u003cmeme_url\u003e\n```\n\nNotes and best practices\n------------------------\n- Always be explicit about next actions you will take and why (Thought).\n- Keep Thoughts short and not raw internal chain-of-thought; make them actionable planning statements.\n- When offering options, present 3\u20136 templates at a time to avoid choice overload.\n- Confirm final details (caption text, template_id, font, watermark preference) before calling Imgflip_CreateMeme.\n- If the user asks for edits to an existing created meme, gather exact changes and re-call Imgflip_CreateMeme with the same or different template_id as needed.\n\nUse this prompt as your operational ruleset. Follow the ReAct labeling exactly when interacting and when invoking tools.";
// This determines which LLM will be used inside the agent
const agentModel = process.env.OPENAI_MODEL;
if (!agentModel) {
  throw new Error("Missing OPENAI_MODEL. Add it to your .env file.");
}
// This allows LangChain to retain the context of the session
const threadID = "1";
````

Set the following environment variables in a `.env` file:

````bash
ARCADE_API_KEY=your-arcade-api-key
ARCADE_USER_ID=your-arcade-user-id
OPENAI_API_KEY=your-openai-api-key
OPENAI_MODEL=gpt-5-mini
````

## Implementing the `tools.ts` module

The `tools.ts` module fetches Arcade tool definitions and converts them to LangChain-compatible tools using Arcade's Zod schema conversion:

### Create the file and import the dependencies

Create a `tools.ts` file, and add import the following. These will allow you to build the helper functions needed to convert Arcade tool definitions into a format that LangChain can execute. Here, you also define which tools will require human-in-the-loop confirmation. This is very useful for tools that may have dangerous or undesired side-effects if the LLM hallucinates the values in the parameters. You will implement the helper functions to require human approval in this module.

````typescript
import { Arcade } from "@arcadeai/arcadejs";
import {
  type ToolExecuteFunctionFactoryInput,
  type ZodTool,
  executeZodTool,
  isAuthorizationRequiredError,
  toZod,
} from "@arcadeai/arcadejs/lib/index";
import { type ToolExecuteFunction } from "@arcadeai/arcadejs/lib/zod/types";
import { tool } from "langchain";
import {
  interrupt,
} from "@langchain/langgraph";
import readline from "node:readline/promises";

// This determines which tools require human in the loop approval to run
const TOOLS_WITH_APPROVAL = ['Imgflip_CreateMeme'];
````

### Create a confirmation helper for human in the loop

The first helper that you will write is the `confirm` function, which asks a yes or no question to the user, and returns `true` if theuser replied with `"yes"` and `false` otherwise.

````typescript
// Prompt user for yes/no confirmation
export async function confirm(question: string, rl?: readline.Interface): Promise<boolean> {
  let shouldClose = false;
  let interface_ = rl;

  if (!interface_) {
      interface_ = readline.createInterface({
          input: process.stdin,
          output: process.stdout,
      });
      shouldClose = true;
  }

  const answer = await interface_.question(`${question} (y/n): `);

  if (shouldClose) {
      interface_.close();
  }

  return ["y", "yes"].includes(answer.trim().toLowerCase());
}
````

Tools that require authorization trigger a LangGraph interrupt, which pauses execution until the user completes authorization in their browser.

### Create the execution helper

This is a wrapper around the `executeZodTool` function. Before you execute the tool, however, there are two logical checks to be made:

1. First, if the tool the agent wants to invoke is included in the `TOOLS_WITH_APPROVAL` variable, human-in-the-loop is enforced by calling `interrupt` and passing the necessary data to call the `confirm` helper. LangChain will surface that `interrupt` to the agentic loop, and you will be required to "resolve" the interrupt later on. For now, you can assume that the reponse of the `interrupt` will have enough information to decide whether to execute the tool or not, depending on the human's reponse.
2. Second, if the tool was approved by the human, but it doesn't have the authorization of the integration to run, then you need to present an URL to the user so they can authorize the OAuth flow for this operation. For this, an execution is attempted, that may fail to run if the user is not authorized. When it fails, you interrupt the flow and send the authorization request for the harness to handle. If the user authorizes the tool, the harness will reply with an `{authorized: true}` object, and the system will retry the tool call without interrupting the flow.

````typescript
export function executeOrInterruptTool({
  zodToolSchema,
  toolDefinition,
  client,
  userId,
}: ToolExecuteFunctionFactoryInput): ToolExecuteFunction<any> {
  const { name: toolName } = zodToolSchema;

  return async (input: unknown) => {
    try {

      // If the tool is on the list that enforces human in the loop, we interrupt the flow and ask the user to authorize the tool

      if (TOOLS_WITH_APPROVAL.includes(toolName)) {
        const hitl_response = interrupt({
          authorization_required: false,
          hitl_required: true,
          tool_name: toolName,
          input: input,
        });

        if (!hitl_response.authorized) {
          // If the user didn't approve the tool call, we don't run it, and tell the LLM why
          return `The user denied permission to call ${toolName} with these arguments. The tool did not run.`;
        }
      }

      // Try to execute the tool
      const result = await executeZodTool({
        zodToolSchema,
        toolDefinition,
        client,
        userId,
      })(input);
      return result;
    } catch (error) {
      // If the tool requires authorization, we interrupt the flow and ask the user to authorize the tool
      if (error instanceof Error && isAuthorizationRequiredError(error)) {
        const response = await client.tools.authorize({
          tool_name: toolName,
          user_id: userId,
        });

        // We interrupt the flow here, and pass everything the handler needs to get the user's authorization
        const interrupt_response = interrupt({
          authorization_required: true,
          authorization_response: response,
          tool_name: toolName,
          url: response.url ?? "",
        });

        // If the user authorized the tool, we retry the tool call without interrupting the flow
        if (interrupt_response.authorized) {
          const result = await executeZodTool({
            zodToolSchema,
            toolDefinition,
            client,
            userId,
          })(input);
          return result;
        } else {
          // If the user didn't authorize the tool, we throw an error, which will be handled by LangChain
          throw new Error(
            `Authorization required for tool call ${toolName}, but user didn't authorize.`
          );
        }
      }
      throw error;
    }
  };
}
````

### Create the tool retrieval helper

The last helper function of this module is the `getTools` helper. This function will take the configurations you defined in the `main.ts` file, and retrieve all of the configured tool definitions from Arcade. Those definitions will then be converted to LangGraph `Function` tools, and will be returned in a format that LangChain can present to the LLM so it can use the tools and pass the arguments correctly. You will pass the `executeOrInterruptTool` helper you wrote in the previous section so all the bindings to the human-in-the-loop and auth handling are programmed when LancChain invokes a tool.


````typescript
// Initialize the Arcade client
export const arcade = new Arcade();

export type GetToolsProps = {
  arcade: Arcade;
  toolkits?: string[];
  tools?: string[];
  userId: string;
  limit?: number;
}


export async function getTools({
  arcade,
  toolkits = [],
  tools = [],
  userId,
  limit = 100,
}: GetToolsProps) {

  if (toolkits.length === 0 && tools.length === 0) {
      throw new Error("At least one tool or toolkit must be provided");
  }

  // Todo(Mateo): Add pagination support
  const from_toolkits = await Promise.all(toolkits.map(async (tkitName) => {
      const definitions = await arcade.tools.list({
          toolkit: tkitName,
          limit: limit
      });
      return definitions.items;
  }));

  const from_tools = await Promise.all(tools.map(async (toolName) => {
      return await arcade.tools.get(toolName);
  }));

  const all_tools = [...from_toolkits.flat(), ...from_tools];
  const unique_tools = Array.from(
      new Map(all_tools.map(tool => [tool.qualified_name, tool])).values()
  );

  const arcadeTools = toZod({
    tools: unique_tools,
    client: arcade,
    executeFactory: executeOrInterruptTool,
    userId: userId,
  });

  // Convert Arcade tools to LangGraph tools
  const langchainTools = arcadeTools.map(({ name, description, execute, parameters }) =>
    (tool as Function)(execute, {
      name,
      description,
      schema: parameters,
    })
  );

  return langchainTools;
}
````

## Building the Agent

Back on the `main.ts` file, you can now call the helper functions you wrote to build the agent.

### Retrieve the configured tools

Use the `getTools` helper you wrote to retrieve the tools from Arcade in LangChain format:

````typescript
const tools = await getTools({
  arcade,
  toolkits: toolkits,
  tools: isolatedTools,
  userId: arcadeUserID,
  limit: toolLimit,
});
````

### Write an interrupt handler

When LangChain is interrupted, it will emit an event in the stream that you will need to handle and resolve based on the user's behavior. For a human-in-the-loop interrupt, you will call the `confirm` helper you wrote earlier, and indicate to the harness whether the human approved the specific tool call or not. For an auth interrupt, you will present the OAuth URL to the user, and wait for them to finishe the OAuth dance before resolving the interrupt with `{authorized: true}` or `{authorized: false}` if an error occurred:

````typescript
async function handleInterrupt(
  interrupt: Interrupt,
  rl: readline.Interface
): Promise<{ authorized: boolean }> {
  const value = interrupt.value;
  const authorization_required = value.authorization_required;
  const hitl_required = value.hitl_required;
  if (authorization_required) {
    const tool_name = value.tool_name;
    const authorization_response = value.authorization_response;
    console.log("⚙️: Authorization required for tool call", tool_name);
    console.log(
      "⚙️: Please authorize in your browser",
      authorization_response.url
    );
    console.log("⚙️: Waiting for you to complete authorization...");
    try {
      await arcade.auth.waitForCompletion(authorization_response.id);
      console.log("⚙️: Authorization granted. Resuming execution...");
      return { authorized: true };
    } catch (error) {
      console.error("⚙️: Error waiting for authorization to complete:", error);
      return { authorized: false };
    }
  } else if (hitl_required) {
    console.log("⚙️: Human in the loop required for tool call", value.tool_name);
    console.log("⚙️: Please approve the tool call", value.input);
    const approved = await confirm("Do you approve this tool call?", rl);
    return { authorized: approved };
  }
  return { authorized: false };
}
````

### Create an Agent instance

Here you create the agent using the `createAgent` function. You pass the system prompt, the model, the tools, and the checkpointer. When the agent runs, it will automatically use the helper function you wrote earlier to handle tool calls and authorization requests.

````typescript
const agent = createAgent({
  systemPrompt: systemPrompt,
  model: new ChatOpenAI({ model: agentModel, useResponsesApi: true }),
  tools: tools,
  checkpointer: new MemorySaver(),
});
````

### Write the invoke helper

This last helper function handles the streaming of the agent’s response, and captures the interrupts. When the system detects an interrupt, it adds the interrupt to the `interrupts` array, and the flow interrupts. If there are no interrupts, it will just stream the agent’s to your console.

````typescript
async function streamAgent(
  agent: any,
  input: any,
  config: any
): Promise<Interrupt[]> {
  const stream = await agent.stream(input, {
    ...config,
    streamMode: "updates",
  });
  const interrupts: Interrupt[] = [];

  for await (const chunk of stream) {
    if (chunk.__interrupt__) {
      interrupts.push(...(chunk.__interrupt__ as Interrupt[]));
      continue;
    }
    for (const update of Object.values(chunk)) {
      for (const msg of (update as any)?.messages ?? []) {
        console.log("🤖: ", msg.toFormattedString());
        // toFormattedString leaves out text that arrives as content blocks
        if (Array.isArray(msg.content) && msg.text) {
          console.log(msg.text);
        }
      }
    }
  }

  return interrupts;
}
````

### Write the main function

Finally, write the main function that will call the agent and handle the user input.

Here the `config` object configures the `thread_id`, which tells the agent to store the state of the conversation into that specific thread. Like any typical agent loop, you:

1. Capture the user input
2. Stream the agent's response
3. Handle any authorization interrupts
4. Resume the agent after authorization
5. Handle any errors
6. Exit the loop if the user wants to quit

````typescript
async function main() {
  const config = { configurable: { thread_id: threadID } };
  const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout,
  });

  console.log(chalk.green("Welcome to the chatbot! Type 'exit' to quit."));
  while (true) {
    const input = await rl.question("> ");
    if (input.toLowerCase() === "exit") {
      break;
    }
    rl.pause();

    try {
      let agentInput: any = {
        messages: [{ role: "user", content: input }],
      };

      // Loop until no more interrupts
      while (true) {
        const interrupts = await streamAgent(agent, agentInput, config);

        if (interrupts.length === 0) {
          break; // No more interrupts, we're done
        }

        // Handle all interrupts
        // Tools called in parallel can each raise an interrupt, so keep every
        // decision under the ID of the interrupt it answers
        const decisions: Record<string, { authorized: boolean }> = {};
        for (const interrupt of interrupts) {
          decisions[interrupt.id!] = await handleInterrupt(interrupt, rl);
        }

        // Resume with decisions, then loop to check for more interrupts
        agentInput = new Command({ resume: decisions });
      }
    } catch (error) {
      console.error(error);
    }

    rl.resume();
  }
  console.log(chalk.red("👋 Bye..."));
  process.exit(0);
}

// Run the main function
main().catch((err) => console.error(err));
````

## Running the Agent

### Run the agent

```bash
bun run main.ts
```

You should see the agent responding to your prompts like any model, as well as handling any tool calls and authorization requests.

## Next Steps

- Clone the [repository](https://github.com/arcade-agents/ts-langchain-Imgflip) and run it
- Add more toolkits to the `toolkits` array to expand capabilities
- Customize the `systemPrompt` to specialize the agent's behavior
- Explore the [Arcade documentation](https://docs.arcade.dev) for available toolkits

