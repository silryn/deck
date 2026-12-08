---
layout: center
highlighter: shiki
css: unocss
colorSchema: dark
transition: fade-out
title: Freehand — The Bitter Lesson Comes to Agent Harnesses
mdc: true
glowSeed: 101
---
<div class="text-center">
  <div
    v-motion
    :initial="{ y: -20, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 100 } }"
    class="text-[10px] tracking-[0.35em] uppercase opacity-40 mb-5"
  >
    Paper briefing · December 2026
  </div>
  <div class="flex items-center justify-center gap-7 mb-6 text-[10px] opacity-55">
    <div class="flex items-center gap-1.5">
      <span class="i-ri-terminal-box-line text-lg text-cyan-300"></span>
      shell
    </div>
    <div class="flex items-center gap-1.5">
      <span class="i-ri-database-2-line text-lg text-violet-300"></span>
      own memory
    </div>
    <div class="flex items-center gap-1.5">
      <span class="i-ri-speed-up-line text-lg text-rose-300"></span>
      a meter
    </div>
  </div>
  <div
    v-motion
    :initial="{ y: 30, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { type: 'spring', stiffness: 90, damping: 14, delay: 250 } }"
    class="text-7xl font-bold mb-4 bg-gradient-to-r from-rose-300 via-fuchsia-200 to-cyan-300 bg-clip-text text-transparent"
  >
    Freehand
  </div>
  <div
    v-motion
    :initial="{ y: 10, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 400 } }"
    class="text-xl opacity-70 mb-3"
  >
    The Bitter Lesson Comes to Agent Harnesses
  </div>
  <div
    v-motion
    :initial="{ y: 10, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 520 } }"
    class="text-xs opacity-50 max-w-xl mx-auto mb-8 leading-relaxed"
  >
    Give the model a shell, its own memory, and a meter — and let it decide everything else.
  </div>
  <div
    v-motion
    :initial="{ y: 10, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 650 } }"
    class="flex items-center justify-center gap-2.5 text-[9.5px]"
  >
    <span class="px-3 py-1 rounded-full border border-rose-400/25 bg-rose-500/10 text-rose-200">5 domains</span>
    <span class="px-3 py-1 rounded-full border border-fuchsia-400/25 bg-fuchsia-500/10 text-fuchsia-200">3 frontier families</span>
    <span class="px-3 py-1 rounded-full border border-cyan-400/25 bg-cyan-500/10 text-cyan-200">191 rounds</span>
    <span class="px-3 py-1 rounded-full border border-emerald-400/25 bg-emerald-500/10 text-emerald-200">11 / 11 settings</span>
  </div>
  <div class="mt-9 text-[9px] opacity-30 tracking-wide">
    Zeng et al. · Microsoft Research Asia + XJTU / ZJU / Fudan · arXiv:2612.02442
  </div>
</div>
<!--

**English:** Good morning, everyone. Today I want to walk through a paper that asks a deceptively simple question about agents: who should make the decisions inside the harness? The obvious answer is "the model," but the entire agent-tooling industry is built on the opposite assumption. Codex, Claude Code, Gemini CLI, and most open-source harnesses all decide, before the model ever sees the task, how to plan, which tools to use, how long a command may run, and what to forget.

This paper, Freehand, from Microsoft Research Asia and several universities, argues that this scaffolding has crossed a line. For weaker models it was a crutch; for frontier models it has become a cage. The proposed alternative is almost aggressively minimal: a shell, an editable memory file, and a meter. That is the whole method.

Over the next twenty-five minutes I will cover the argument, the design, and the evidence: five domains, three frontier model families, 191 evaluation rounds. I will also be explicit about where the evidence is thin. The paper is on arXiv, and I have bundled the PDF with this deck so you can read the appendices afterward.

**中文**：大家好。今天分享的这篇论文问了一个看起来很简单的问题：agent harness 里的决定，到底应该由谁来做？直觉答案是“模型”，但整个 agent 工具生态恰恰建立在相反的假设上。Codex、Claude Code、Gemini CLI，以及大多数开源 harness，都会在模型看到任务之前，就替它决定好怎么规划、用什么工具、一条命令能跑多久、以及该忘掉什么。

这篇来自 MSRA 和几所高校的论文叫 Freehand。它的核心论点是：这套脚手架已经越过了临界点。对弱模型，它是拐杖；对前沿模型，它变成了牢笼。论文提出的替代方案极简：一个 shell、一个可编辑的记忆文件、一个仪表盘，就这三样。

接下来的二十多分钟，我会讲清楚论点、设计和证据——五个领域、三个前沿模型家族、191 个评测轮。我也会明确说明证据薄弱的地方。论文在 arXiv 上，PDF 我也打包进了这个 deck，方便大家回去读附录。

**Transition:** Let me start with the thesis, because every design choice and every experiment follows from it.

-->

---
layout: center
glowSeed: 211
glowHue: 330
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    00 · The thesis
  </div>
  <h2 class="text-3xl font-bold mb-4">
    Presets are a crutch — until they become a cage
  </h2>
  <div class="rounded-2xl border border-white/10 bg-white/5 px-6 py-4 mb-5">
    <div class="text-lg leading-relaxed text-white/85">
      “For weaker models these presets are a <span class="text-rose-300 font-semibold">crutch</span>;
      for frontier models they become a <span class="text-cyan-300 font-semibold">cage</span>.”
    </div>
    <div class="text-[10px] opacity-40 mt-2">— the paper’s one-line summary</div>
  </div>
  <div class="grid grid-cols-2 gap-4 mb-5">
    <div class="rounded-2xl border border-rose-400/20 bg-rose-500/5 px-5 py-4">
      <div class="flex items-center gap-2 mb-2">
        <span class="i-ri-shield-check-line text-lg text-rose-300"></span>
        <span class="font-semibold text-sm text-rose-200">Crutch · weaker models</span>
      </div>
      <div class="text-[10.5px] opacity-60 leading-relaxed">
        Presets prevent errors the model cannot yet avoid: a fixed timeout rescues it from an interactive prompt; a tool suite saves it from learning the system; a compactor keeps it inside the window.
      </div>
    </div>
    <div class="rounded-2xl border border-cyan-400/20 bg-cyan-500/5 px-5 py-4">
      <div class="flex items-center gap-2 mb-2">
        <span class="i-ri-lock-line text-lg text-cyan-300"></span>
        <span class="font-semibold text-sm text-cyan-200">Cage · frontier models</span>
      </div>
      <div class="text-[10.5px] opacity-60 leading-relaxed">
        Every preset is fixed before the task is seen. A stronger model has better in-task evidence — an error message, a test result, an estimate of runtime — and the preset overrides it, while still charging tokens and turns.
      </div>
    </div>
  </div>
  <div class="flex items-center gap-3">
    <span class="text-[10px] opacity-40 shrink-0">model capability</span>
    <div class="flex-1 h-1.5 rounded-full bg-gradient-to-r from-rose-500/70 via-white/20 to-cyan-400/80"></div>
    <span class="i-ri-arrow-right-s-line text-lg opacity-40"></span>
    <span class="text-[10px] opacity-40 shrink-0">presets flip sign</span>
  </div>
  <div class="mt-2 text-[10px] opacity-40 text-center">
    A preset pays off only while the errors it prevents outweigh the correct adjustments it blocks.
  </div>
</div>
<!--

**English:** The frame comes from Sutton's Bitter Lesson: knowledge we build into AI systems helps at first, and is eventually outgrown by general methods. The paper's claim is that this lesson has now reached the harness layer. A preset is not just a feature; it is a decision made before the task exists. A fixed timeout, a tool suite, a compaction threshold—each one encodes an assumption about what the model will need.

For a weaker model, those assumptions prevent errors the model cannot yet avoid. A fixed timeout rescues it from an interactive prompt. A tool suite saves it from learning the system. A compactor keeps it inside the context window. The preset pays off as long as the errors it prevents outweigh the correct adjustments it blocks. But a frontier model has better evidence during the task—an error message, a test result, an estimate of how long a job will run. When the model can use that evidence better than the preset can anticipate it, the balance flips. The same component stops catching mistakes and starts overriding better decisions, while still charging its overhead in tokens and turns at every step.

That is the crutch-to-cage transition. Notice what the claim is not. It is not "harnesses are bad," and it is not "every model should be minimal." It is conditional: the optimal amount of scaffolding is a function of model capability. And that makes it falsifiable. If the thesis is right, the same harness should help weaker models and hurt stronger ones. We can test that directly, and the paper does.

**中文**：这个框架来自 Sutton 的 Bitter Lesson：我们写进 AI 系统里的知识，一开始有用，但最终会被更通用的方法超越。论文说，这个规律现在来到了 harness 层。一个预设不只是功能，它是在任务存在之前就做好的决定。固定超时、工具集、压缩阈值，每一条都编码了一个关于“模型接下来需要什么”的假设。

对弱模型，这些假设能防住它暂时还防不住的错误：固定超时把它从交互式提示里救出来，工具集让它不用先学系统，压缩器让它不超窗口。只要“防住的错误”大于“挡住的正确调整”，预设就是划算的。但前沿模型在任务过程中有更好的证据——错误信息、测试结果、对任务耗时的估计。当模型比预设更会用这些证据时，天平就翻了。同一个组件不再防错，而是覆盖更好的决定，同时每一轮还要继续收 token 和轮次的税。

这就是“拐杖变牢笼”。注意它不是说“harness 都不好”，也不是说“所有模型都该极简”。它是条件性的：最优脚手架量是模型能力的函数。正因如此，它可以被证伪。如果论点成立，同一个 harness 应该在弱模型上帮忙、在强模型上添乱。这个预测可以直接测，论文也测了。

**Transition:** If presets are the problem, we need to be precise about what a preset is. The paper reduces it to three decisions.

-->

---
layout: center
glowSeed: 329
glowHue: 275
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    01 · The diagnosis
  </div>
  <h2 class="text-3xl font-bold mb-1">
    Every harness decides three things before the task
  </h2>
  <div class="text-[10px] opacity-45 mb-5">
    One ReAct loop, three axes of intervention. The audit covers 8 developer harnesses plus mini-swe-agent.
  </div>
  <div class="grid grid-cols-3 gap-3.5">
    <div class="rounded-2xl border border-rose-400/20 bg-rose-500/5 px-4 py-4">
      <div class="flex items-center justify-between mb-3">
        <span class="text-[9px] font-mono px-2 py-0.5 rounded bg-rose-500/15 text-rose-200 border border-rose-400/20">A1</span>
        <span class="i-ri-file-text-line text-xl text-rose-300"></span>
      </div>
      <div class="font-semibold text-sm text-rose-200 mb-1">Strategy</div>
      <div class="text-[10px] opacity-60 leading-relaxed mb-3">
        How to approach the task: workflow stages, coding conventions, verification rituals.
      </div>
      <div class="text-[9px] opacity-45 leading-relaxed font-mono">
        Codex · rg-first, test rules<br>
        Gemini CLI · research → strategy → execute<br>
        Claude Code · read-before-edit
      </div>
    </div>
    <div class="rounded-2xl border border-amber-400/20 bg-amber-500/5 px-4 py-4">
      <div class="flex items-center justify-between mb-3">
        <span class="text-[9px] font-mono px-2 py-0.5 rounded bg-amber-500/15 text-amber-200 border border-amber-400/20">A2</span>
        <span class="i-ri-tools-line text-xl text-amber-300"></span>
      </div>
      <div class="font-semibold text-sm text-amber-200 mb-1">Execution</div>
      <div class="text-[10px] opacity-60 leading-relaxed mb-3">
        How to act and how long to wait: a fixed tool vocabulary, observation shaping, timeouts.
      </div>
      <div class="text-[9px] opacity-45 leading-relaxed font-mono">
        23 tools · Codex<br>
        22 tools · Claude Code<br>
        30 s hard cutoff · mini-swe-agent
      </div>
    </div>
    <div class="rounded-2xl border border-violet-400/20 bg-violet-500/5 px-4 py-4">
      <div class="flex items-center justify-between mb-3">
        <span class="text-[9px] font-mono px-2 py-0.5 rounded bg-violet-500/15 text-violet-200 border border-violet-400/20">A3</span>
        <span class="i-ri-history-line text-xl text-violet-300"></span>
      </div>
      <div class="font-semibold text-sm text-violet-200 mb-1">Memory</div>
      <div class="text-[10px] opacity-60 leading-relaxed mb-3">
        What to carry forward: an append-only log plus passive compaction at a fixed threshold.
      </div>
      <div class="text-[9px] opacity-45 leading-relaxed font-mono">
        90% · Codex auto-summary<br>
        80% · DeepSeek Harness<br>
        near-limit · Claude Code
      </div>
    </div>
  </div>
  <div class="mt-4 rounded-xl border border-white/10 bg-white/5 px-5 py-2.5 text-[10px] opacity-60 text-center">
    The harness keeps permissions and budgets — but presets also decide <span class="text-white/85">how</span> the task is solved.
  </div>
</div>
<!--

**English:** Every turn of an agent loop resolves three questions: what to do next, how to act and how long to wait, and which evidence to carry forward. The paper labels them A1 strategy, A2 execution, and A3 memory. It is a useful decomposition because it is exhaustive at the level of the loop.

A1 is the strategy layer: system prompts, workflow stages, coding conventions, verification rituals, runtime reminders. Codex tells the model to search with rg first and batch reads; Gemini CLI prescribes a research-strategy-execution lifecycle; Claude Code requires reading files before editing and injects system reminders during execution. A2 is the execution layer: the tool vocabulary, the observation channel, and fixed limits such as timeouts. Codex exposes 23 tools, Claude Code 22, DeepSeek Harness 34, and mini-swe-agent hardcodes a 30-second cutoff. A3 is memory: an append-only log plus passive compaction at a fixed threshold—90 percent of the window for Codex, 80 percent for DeepSeek Harness, near the limit for Claude Code.

The important nuance is that none of these are mistakes. They encode hard-won lessons about models that could not yet plan over long horizons, build their own tools, or keep context in order. For those models they genuinely help. The question is whether they still help when the model can do those things itself. Also note the boundary: permissions, sandboxing, and total budgets stay with the host. The paper is arguing about task-solving decisions, not about removing safety boundaries.

**中文**：agent 每一轮只解决三个问题：接下来做什么、怎么执行以及等多久、把哪些证据带到下一轮。论文把它们叫做 A1 策略、A2 执行、A3 记忆。这个分解的好处是穷尽——在循环层面，没有第四件事。

A1 是策略层：系统提示、工作流阶段、编码规范、验证仪式、运行时提醒。Codex 要求先用 rg 搜索、并行读；Gemini CLI 规定 research–strategy–execution 生命周期；Claude Code 要求编辑前先读文件，并在执行中注入 system-reminder。A2 是执行层：工具词表、观察通道、固定限制比如超时。Codex 23 个工具、Claude Code 22 个、DeepSeek Harness 34 个，mini-swe-agent 则硬编码 30 秒超时。A3 是记忆：只追加的日志，加上固定阈值的被动压缩——Codex 是窗口的 90%，DeepSeek Harness 是 80%，Claude Code 接近上限才压缩。

关键细节是：这些都不是错误。它们编码了来之不易的经验，针对的是还不会长程规划、不会自己造工具、不会整理上下文的模型。对那类模型，它们确实有用。问题在于：当模型自己会做这些事时，它们是否还有用。另外要注意边界：权限、沙箱、总预算仍然归 host；论文讨论的是任务求解的决定，不是取消安全边界。

**Transition:** The paper does not just assert that harnesses are heavy. It audited them.

-->

---
layout: center
glowSeed: 447
glowHue: 300
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    01 · The diagnosis
  </div>
  <h2 class="text-2xl font-bold mb-1">
    The audit: a lot of scaffolding, re-sent every turn
  </h2>
  <div class="text-[10px] opacity-45 mb-4">
    Static system-prefix tokens and enabled built-in tools in default sessions.
  </div>
  <div class="rounded-2xl border border-white/10 bg-white/5 px-5 py-4">
    <div class="flex items-center gap-2 text-[8.5px] uppercase tracking-wider opacity-35 mb-3">
      <span class="w-24">harness</span>
      <span class="flex-1">static prefix · re-sent every turn</span>
      <span class="w-12 text-right">tokens</span>
      <span class="w-10 text-right">tools</span>
    </div>
    <div class="space-y-2 text-[10px]">
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">Codex</div>
        <div class="flex-1 h-3 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-rose-600 to-rose-400" style="width:100%"></div>
        </div>
        <div class="w-12 text-right font-mono text-rose-200">15.1K</div>
        <div class="w-10 text-right font-mono opacity-45">23</div>
      </div>
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">Gemini CLI</div>
        <div class="flex-1 h-3 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-rose-600 to-rose-400" style="width:63%"></div>
        </div>
        <div class="w-12 text-right font-mono text-rose-200">9.5K</div>
        <div class="w-10 text-right font-mono opacity-45">16</div>
      </div>
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">Claude Code</div>
        <div class="flex-1 h-3 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-rose-600 to-rose-400" style="width:56%"></div>
        </div>
        <div class="w-12 text-right font-mono text-rose-200">8.5K</div>
        <div class="w-10 text-right font-mono opacity-45">22</div>
      </div>
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">DeepSeek Harness</div>
        <div class="flex-1 h-3 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-amber-600 to-amber-400" style="width:43%"></div>
        </div>
        <div class="w-12 text-right font-mono text-amber-200">6.5K</div>
        <div class="w-10 text-right font-mono opacity-45">34</div>
      </div>
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">OpenCode</div>
        <div class="flex-1 h-3 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-amber-600 to-amber-400" style="width:34%"></div>
        </div>
        <div class="w-12 text-right font-mono text-amber-200">5.2K</div>
        <div class="w-10 text-right font-mono opacity-45">10</div>
      </div>
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">Pi</div>
        <div class="flex-1 h-3 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-violet-600 to-violet-400" style="width:8%"></div>
        </div>
        <div class="w-12 text-right font-mono text-violet-200">1.2K</div>
        <div class="w-10 text-right font-mono opacity-45">4</div>
      </div>
      <div class="flex items-center gap-2 pt-1 border-t border-white/10">
        <div class="w-24 text-right text-cyan-200 font-semibold">Freehand</div>
        <div class="flex-1 h-3.5 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-cyan-500 to-cyan-300" style="width:2.3%"></div>
        </div>
        <div class="w-12 text-right font-mono text-cyan-200 font-semibold">0.35K</div>
        <div class="w-10 text-right font-mono text-cyan-200">1</div>
      </div>
    </div>
  </div>
  <div class="mt-3 flex items-center justify-center gap-2 text-[10px] opacity-55">
    <span class="i-ri-flashlight-line text-cyan-300"></span>
    <span>93–98% smaller static prefix than any audited harness — before the first action.</span>
  </div>
</div>
<!--

**English:** This chart is the audit. The left side lists the harness, the bar is the static system prefix that gets re-sent on every single turn, and the right columns show the token count and the number of built-in tools. Codex carries 15.1K tokens and 23 tools. Gemini CLI 9.5K and 16. Claude Code 8.5K and 22. DeepSeek Harness 6.5K and 34. OpenCode 5.2K and 10. Pi, the lightest mainstream harness, still carries 1.2K and 4 tools. Freehand carries 0.35K and one tool.

The key phrase is "re-sent every turn." This is not a one-time setup cost. It is a permanent tax on context, on cost, and on attention, paid at every step of every trajectory. Even if the tokens were free, they would still compete with the task evidence for the model's attention. And because cost scales with input tokens, this tax compounds over long horizons.

The audit covers eight developer harnesses plus mini-swe-agent. For open-source repositories they traced the code path from initialization through prompt assembly, tool registration, execution, truncation, and compaction. For proprietary distributions like Claude Code they inspected official releases and captured isolated outbound API payloads, so they could see the exact assembled prompt and tool schemas without inheriting a user's configuration. The numbers are defaults—users can customize—but defaults are what most people actually run. And the final line is the summary: Freehand's static prefix is 93 to 98 percent smaller than any audited harness, before the first action is taken.

**中文**：这张图就是审计结果。左边是 harness，条形长度是“每一轮都会重新发送”的静态系统前缀，右边两列是 token 数和内置工具数。Codex 是 15.1K token、23 个工具；Gemini CLI 9.5K、16 个；Claude Code 8.5K、22 个；DeepSeek Harness 6.5K、34 个；OpenCode 5.2K、10 个；最轻的主流 harness Pi 也有 1.2K 和 4 个工具。Freehand 是 0.35K、1 个工具。

关键词是“每一轮重发”。这不是一次性的安装成本，而是对上下文、成本和注意力的永久税，在每条轨迹的每一步都要交。就算 token 免费，它们也会和任务证据争夺模型的注意力。而 API 成本按输入 token 计费，所以这个税在长任务上会复利。

审计覆盖 8 个开发者 harness 加 mini-swe-agent。开源项目走源码路径：从初始化、prompt 组装、工具注册、执行调度、输出截断到历史压缩。闭源分发比如 Claude Code，则检查官方 release，并抓取隔离的 API 请求，看到精确组装后的 prompt 和工具 schema，同时不继承用户配置。这些数字是默认配置——用户可以改——但大多数人跑的就是默认配置。最后一行是总结：Freehand 的静态前缀比任何被审计的 harness 小 93% 到 98%，而且这是在第一个动作之前。

**Transition:** Numbers are abstract. Here is what they look like when they bite.

-->

---
layout: center
glowSeed: 563
glowHue: 350
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    01 · The diagnosis
  </div>
  <h2 class="text-3xl font-bold mb-1">
    Four ways a preset bites
  </h2>
  <div class="text-[10px] opacity-45 mb-5">
    Same task. Same model. Different harness.
  </div>
  <div class="grid grid-cols-2 gap-3.5">
    <div class="rounded-2xl border border-rose-400/20 bg-rose-500/5 px-5 py-4">
      <div class="flex items-start justify-between mb-2">
        <div>
          <div class="text-2xl font-bold text-rose-200 leading-none">334</div>
          <div class="text-[9px] uppercase tracking-wider opacity-45 mt-1">polling steps</div>
        </div>
        <span class="i-ri-timer-line text-2xl text-rose-300"></span>
      </div>
      <div class="text-[10.5px] opacity-65 leading-relaxed">
        A hardcoded 30 s timeout cuts off a long job, so the model polls. <span class="text-white/70">mini-swe-agent</span> on Terminal-Bench 4, <span class="font-mono">ctr-optimization</span>.
      </div>
    </div>
    <div class="rounded-2xl border border-amber-400/20 bg-amber-500/5 px-5 py-4">
      <div class="flex items-start justify-between mb-2">
        <div>
          <div class="text-2xl font-bold text-amber-200 leading-none">430</div>
          <div class="text-[9px] uppercase tracking-wider opacity-45 mt-1">tool calls</div>
        </div>
        <span class="i-ri-cursor-line text-2xl text-amber-300"></span>
      </div>
      <div class="text-[10.5px] opacity-65 leading-relaxed">
        With 20+ GUI tools, every action, capture, and image view is its own call. <span class="text-white/70">Codex</span> on OSWorld 2.1, railway booking.
      </div>
    </div>
    <div class="rounded-2xl border border-violet-400/20 bg-violet-500/5 px-5 py-4">
      <div class="flex items-start justify-between mb-2">
        <div>
          <div class="text-2xl font-bold text-violet-200 leading-none">9.09M</div>
          <div class="text-[9px] uppercase tracking-wider opacity-45 mt-1">input tokens</div>
        </div>
        <span class="i-ri-file-text-line text-2xl text-violet-300"></span>
      </div>
      <div class="text-[10.5px] opacity-65 leading-relaxed">
        A read tool loads a 78-page filing into context at call 3; every later call re-sends it. <span class="text-white/70">OpenCode</span> on Agents’ Last Exam.
      </div>
    </div>
    <div class="rounded-2xl border border-fuchsia-400/20 bg-fuchsia-500/5 px-5 py-4">
      <div class="flex items-start justify-between mb-2">
        <div>
          <div class="text-2xl font-bold text-fuchsia-200 leading-none">10 / 10</div>
          <div class="text-[9px] uppercase tracking-wider opacity-45 mt-1">false refusals</div>
        </div>
        <span class="i-ri-forbid-line text-2xl text-fuchsia-300"></span>
      </div>
      <div class="text-[10.5px] opacity-65 leading-relaxed">
        A 3,000-word first-party prompt makes a benign structural-biology task look unsafe. <span class="text-white/70">Codex prompt</span> on ALE, <span class="font-mono">zdock</span>.
      </div>
    </div>
  </div>
  <div class="mt-4 text-[10px] opacity-40 text-center">
    Each number is a single illustrative run; the controlled evidence comes later.
  </div>
</div>
<!--

**English:** Four vignettes, each a different failure mode of a preset. The first is a fixed timeout. On Terminal-Bench 4's ctr-optimization task, mini-swe-agent's 30-second cutoff interrupts a long job, so the model backgrounds it and polls. The result is 334 polling steps for what should have been one wait. The preset was meant to prevent a hang; it manufactured a polling loop.

The second is a tool suite. On OSWorld's railway-booking task, Codex has more than twenty GUI tools. Acting, capturing the screen, and viewing the image are three separate tool calls, and there are hundreds of actions, so the run reaches 430 calls. The model is not choosing a bad strategy; the interface gives it no way to batch.

The third is an observation channel. On Agents' Last Exam, OpenCode's dedicated read tool loads a 78-page financial filing into context at call three. Every later call re-sends that entire PDF. The run costs 9.09 million input tokens, and most of it is the same document being paid for again and again.

The fourth is a prompt. On a benign structural-biology task, the native Codex prompt refuses on the first turn in all three rounds. Later we will see a controlled swap: keeping Freehand's interface and loop but inserting only Codex's system prompt—which has no biosecurity clause—triggers refusals in ten out of ten runs. These four are single illustrative runs, not statistics; they preview the mechanisms that the controlled experiments will isolate.

**中文**：四个小案例，对应四种预设失效方式。第一个是固定超时。在 Terminal-Bench 4 的 ctr-optimization 上，mini-swe-agent 的 30 秒超时打断了长任务，模型只能把它放到后台再轮询，结果本来一次等待变成了 334 次轮询。预设本来是为了防卡死，却制造了一个轮询循环。

第二个是工具集。在 OSWorld 的订票任务上，Codex 有二十多个 GUI 工具。点击、截屏、看图是三次独立调用，而任务有几百个动作，于是整轮跑到 430 次调用。模型不是选了坏策略，而是接口根本没给它批处理的机会。

第三个是观察通道。在 Agents' Last Exam 上，OpenCode 的专用 read 工具在第 3 次调用时把一份 78 页的财报整个读进上下文，之后每次调用都要重发整份 PDF。这一轮花了 909 万输入 token，大部分是在为同一份文档反复付费。

第四个是提示词。在一个良性的结构生物学任务上，Codex 原生 prompt 在 3 轮里全部首轮拒答。后面我们会看到一个受控替换：保留 Freehand 的接口和循环，只换入 Codex 的系统 prompt——里面并没有生物安全条款——结果 10 次里 10 次拒答。这四个都是单次示例，不是统计证据；它们只是预告后面受控实验要隔离的机制。

**Transition:** So what does the opposite design look like? Freehand keeps the loop and changes the decider.

-->

---
layout: center
glowSeed: 677
glowHue: 200
---
<div class="max-w-5xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    02 · Freehand
  </div>
  <h2 class="text-3xl font-bold mb-1">
    Same loop. Different decider.
  </h2>
  <div class="text-[10px] opacity-45 mb-3">
    Shell + own memory + a meter. Nothing else is decided for the model.
  </div>
  <div class="rounded-xl bg-white p-2 shadow-2xl">
    <img src="./assets/harness-overview.png" alt="Mainstream harnesses versus Freehand" class="w-full rounded-lg" />
  </div>
  <div class="mt-3 flex items-center justify-center gap-2 text-[9px]">
    <span class="px-2.5 py-1 rounded-full border border-cyan-400/25 bg-cyan-500/10 text-cyan-200">~200-word prompt</span>
    <span class="px-2.5 py-1 rounded-full border border-cyan-400/25 bg-cyan-500/10 text-cyan-200">1 bash tool</span>
    <span class="px-2.5 py-1 rounded-full border border-cyan-400/25 bg-cyan-500/10 text-cyan-200">editable transcript.json</span>
    <span class="px-2.5 py-1 rounded-full border border-cyan-400/25 bg-cyan-500/10 text-cyan-200">one-line status footer</span>
  </div>
</div>
<!--

**English:** This is the paper's Figure 2, and it is the whole design in one picture. On the left, the mainstream pattern: a detailed instruction stack feeds the model, a suite of twenty-plus preset tools mediates every action, runtime reminders keep steering, and memory is compacted at a fixed threshold, here 90 percent. On the right, Freehand: the model gets a short runtime description, one bash tool whose timeout the model sets itself, and memory it manages directly. The observe-reason-act loop is unchanged.

That is the key point: Freehand adds no new component to the agent loop. It does not invent a new architecture. What it changes is who makes the decisions inside the loop—and it gives the model the means to make them. One general mechanism replaces many special-purpose ones: file tools, image viewers, compactors, memory interfaces, GUI toolkits. The model can build any of those with bash when a task needs them, and skip them when it does not.

The four chips at the bottom are the entire model-facing surface: a roughly 200-word prompt, one bash tool, an editable transcript.json, and a one-line status footer. Nothing else. And this same surface is used across all five domains and all three model families. There is no per-domain tool, no per-model prompt, no task-specific workflow. That uniformity is itself part of the claim.

**中文**：这是论文的 Figure 2，一张图就是整个设计。左边是主流模式：一长串指令喂给模型，二十多个预设工具中介每一个动作，运行时提醒不断纠偏，记忆在固定阈值——这里是 90%——被压缩。右边是 Freehand：模型拿到一段很短的运行时描述、一个由它自己设超时的 bash 工具、以及由它直接管理的记忆。observe–reason–act 循环本身没变。

关键点是：Freehand 没有给 agent 循环增加任何新组件，也没有发明新架构。它改变的是循环里“谁做决定”，并且把做决定所需的杠杆交给模型。一个通用机制替代了很多专用机制：文件工具、看图工具、压缩器、记忆接口、GUI 工具包。任务需要时，模型可以用 bash 自己造；不需要时就跳过。

底部四个标签就是模型看到的全部界面：约 200 词的 prompt、一个 bash 工具、一个可编辑的 transcript.json、一行状态栏。没有别的。而且同一套界面用在五个领域、三个模型家族上，没有按领域加工具，没有按模型改 prompt，也没有任务专用工作流。这种统一性本身就是论文主张的一部分。

**Transition:** Let's take the three surfaces one at a time, starting with the prompt.

-->

---
layout: center
glowSeed: 791
glowHue: 190
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    02 · Freehand · A1
  </div>
  <h2 class="text-2xl font-bold mb-4">
    A prompt that describes the runtime, not the work
  </h2>
  <div class="grid grid-cols-2 gap-4">
    <div class="rounded-2xl border border-cyan-400/20 bg-cyan-500/5 px-5 py-4">
      <div class="flex items-center gap-2 mb-3">
        <span class="i-ri-file-text-line text-lg text-cyan-300"></span>
        <span class="text-[9px] uppercase tracking-wider opacity-45">verbatim excerpt</span>
      </div>
      <div class="text-[10.5px] leading-relaxed text-white/80 space-y-2.5">
        <p>
          “You are a coding agent. You run inside a minimal framework: one loop that sends this conversation to you, executes the tools you call, and appends their results.
          <span class="text-cyan-200">Nothing else is decided for you.</span> How you approach the task, how you use your context, and so on are all yours to manage.”
        </p>
        <p class="opacity-70">
          “Your editable context is stored in <span class="font-mono text-cyan-200">{transcript_path}</span>. … To view an image, add it as an image block to the transcript; you will see it on the next turn.”
        </p>
      </div>
    </div>
    <div class="space-y-3">
      <div class="rounded-2xl border border-emerald-400/20 bg-emerald-500/5 px-4 py-3">
        <div class="text-[9px] uppercase tracking-wider text-emerald-200/70 mb-2">What it does say</div>
        <div class="space-y-1.5 text-[10px] opacity-70">
          <div class="flex items-start gap-2"><span class="i-ri-check-line text-emerald-300 mt-0.5"></span><span>How the execution loop works</span></div>
          <div class="flex items-start gap-2"><span class="i-ri-check-line text-emerald-300 mt-0.5"></span><span>Where memory lives and how to edit it</span></div>
          <div class="flex items-start gap-2"><span class="i-ri-check-line text-emerald-300 mt-0.5"></span><span>What the status footer reports</span></div>
          <div class="flex items-start gap-2"><span class="i-ri-check-line text-emerald-300 mt-0.5"></span><span>How to end the task: reply without a tool call</span></div>
        </div>
      </div>
      <div class="rounded-2xl border border-rose-400/20 bg-rose-500/5 px-4 py-3">
        <div class="text-[9px] uppercase tracking-wider text-rose-200/70 mb-2">What it never says</div>
        <div class="grid grid-cols-2 gap-x-3 gap-y-1.5 text-[9.5px] opacity-60">
          <div class="flex items-center gap-1.5"><span class="i-ri-close-line text-rose-300"></span>workflow</div>
          <div class="flex items-center gap-1.5"><span class="i-ri-close-line text-rose-300"></span>coding rules</div>
          <div class="flex items-center gap-1.5"><span class="i-ri-close-line text-rose-300"></span>tool preferences</div>
          <div class="flex items-center gap-1.5"><span class="i-ri-close-line text-rose-300"></span>runtime reminders</div>
        </div>
      </div>
      <div class="rounded-xl border border-white/10 bg-white/5 px-4 py-2.5 flex items-center justify-between">
        <span class="text-[9.5px] opacity-50">static prefix</span>
        <span class="text-[10px] font-mono"><span class="text-cyan-200 font-semibold">0.35K</span> <span class="opacity-35">vs 8.5K–15.1K</span></span>
      </div>
    </div>
  </div>
</div>
<!--

**English:** The first surface is A1, strategy. The paper's prompt is about two hundred words, and the key sentence is in the middle: "Nothing else is decided for you. How you approach the task, how you use your context, and so on are all yours to manage." That is the entire strategy layer. The prompt describes how the runtime works—there is one loop, the model calls tools, results are appended, the transcript lives at a given path, a status footer appears after every turn, and replying without a tool call ends the task. It does not describe how to approach the work.

Look at the two lists on the right. What it does say: how the loop works, where memory lives and how to edit it, what the footer reports, and how to terminate. What it never says: workflow, coding rules, tool preferences, runtime reminders. Compare that with Codex's 3.3-thousand-word prompt, Gemini's research-strategy-execution lifecycle, or Claude Code's read-before-edit rule and recurring reminders. Those are all decisions made before the model sees the task.

The static-prefix comparison is at the bottom: 0.35K tokens versus 8.5K to 15.1K. But the more important difference is qualitative. A prescriptive prompt does not just cost tokens; it installs priors. It tells the model what kind of solution to look for. A descriptive prompt gives the model the interface contract and lets the task determine the strategy. The same prompt is used across every model and benchmark, so any gain cannot come from per-model prompt tuning.

**中文**：第一个面是 A1，策略。论文的 prompt 大约两百词，最关键的一句在中间：“Nothing else is decided for you. How you approach the task, how you use your context, and so on are all yours to manage.” 整个策略层就这一句。它描述运行时怎么工作：只有一个循环，模型调用工具，结果被追加，transcript 在某个路径，每轮后有一行状态栏，不带工具直接回复就结束任务。它不描述“该怎么解题”。

看右边两列。它说了什么：循环怎么跑、记忆在哪、怎么编辑、状态栏报告什么、怎么结束。它从不说：工作流、编码规范、工具偏好、运行时提醒。对比 Codex 三千三百词的 prompt、Gemini 的 research–strategy–execution 生命周期、Claude Code 的 read-before-edit 和反复提醒——那些都是在模型看到任务之前就做好的决定。

底部是静态前缀对比：0.35K 对 8.5K 到 15.1K。但更重要的差别是定性的。规定性的 prompt 不只是花 token，它还会装上一套先验，告诉模型“该找什么样的解”。描述性的 prompt 只给接口契约，让任务本身决定策略。而且所有模型、所有 benchmark 用同一份 prompt，所以任何收益都不可能来自按模型调 prompt。

**Transition:** The second surface is execution, and the key design choice is not bash. It is the clock.

-->

---
layout: center
glowSeed: 907
glowHue: 185
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    02 · Freehand · A2
  </div>
  <h2 class="text-2xl font-bold mb-4">
    One tool, with the clock in the model’s hands
  </h2>
  <div class="grid grid-cols-2 gap-4">
    <div>
      <div class="rounded-2xl border border-white/10 bg-black/30 px-5 py-4 mb-3">
        <div class="flex items-center gap-2 mb-3">
          <span class="i-ri-terminal-window-line text-lg text-cyan-300"></span>
          <span class="text-[9px] uppercase tracking-wider opacity-40">the entire tool surface</span>
        </div>
        <pre class="text-[10px] leading-relaxed font-mono text-cyan-100/85">bash(command: string, timeout_s?: integer)
<span class="text-white/35"># default:  120 s</span>
<span class="text-white/35"># range:    1 s – 86,400 s  (24 h)</span>
<span class="text-white/35"># returns:  stdout + stderr + exit code</span>
<span class="text-white/35"># no tool call in a reply  →  task ends</span></pre>
      </div>
      <div class="rounded-2xl border border-cyan-400/20 bg-cyan-500/5 px-5 py-3 text-center">
        <div class="text-3xl font-bold text-cyan-200 leading-none">23 <span class="text-white/30">→</span> 1</div>
        <div class="text-[9px] uppercase tracking-wider opacity-45 mt-1.5">tools available to the model</div>
      </div>
    </div>
    <div class="space-y-3">
      <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3">
        <div class="flex items-center gap-2 mb-1.5">
          <span class="i-ri-timer-line text-lg text-cyan-300"></span>
          <span class="font-semibold text-xs text-cyan-200">Per-command timeouts</span>
        </div>
        <div class="text-[10px] opacity-60 leading-relaxed">
          The model decides how long each command deserves. It can wait 24 minutes in one call instead of polling a 30-second cutoff.
        </div>
      </div>
      <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3">
        <div class="flex items-center gap-2 mb-1.5">
          <span class="i-ri-code-s-slash-line text-lg text-violet-300"></span>
          <span class="font-semibold text-xs text-violet-200">Scripts, not tool chains</span>
        </div>
        <div class="text-[10px] opacity-60 leading-relaxed">
          The model writes probes, parsers, verification pipelines, and custom domain tools at the granularity each task needs.
        </div>
      </div>
      <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3">
        <div class="flex items-center gap-2 mb-1.5">
          <span class="i-ri-stack-line text-lg text-emerald-300"></span>
          <span class="font-semibold text-xs text-emerald-200">One interface, five domains</span>
        </div>
        <div class="text-[10px] opacity-60 leading-relaxed">
          No GUI toolkit, no MCP server, no file/search/image wrapper. The same bash handle runs terminal, science, knowledge, desktop, and workflow tasks.
        </div>
      </div>
    </div>
  </div>
</div>
<!--

**English:** The second surface is A2, execution. Freehand exposes exactly one function tool: bash(command, timeout_s). The default timeout is 120 seconds, but the model may specify anything from one second to 86,400 seconds—24 hours. It gets back stdout, stderr, and the exit code. Replying without a tool call terminates the loop cleanly. That is the entire action space.

Why a general execution primitive instead of a tool suite? Because bash is Turing-complete and the model already speaks it fluently. It can invoke system utilities, use libraries, write a parser, build a domain-specific tool, or run a long simulation. It can choose the right level of abstraction for the problem instead of being forced into a fixed vocabulary. The static prefix drops from 23 tools to one, but the more important change is that the model can construct the abstraction the task needs.

The critical comparison is mini-swe-agent. It also exposes only bash, and it is also minimal. But it still fixes the workflow with a six-step checklist and hardcodes a 30-second timeout. On Terminal-Bench 4 it trails Freehand by 3.5 points at 35 percent higher cost. That isolates the real variable: it is not the number of tools, it is who controls the levers. A shell with a fixed cutoff still takes away the decision that matters on a long-horizon task. Freehand can wait 24 minutes in a single call; a fixed-timeout agent has to poll, and polling multiplies calls and tokens.

**中文**：第二个面是 A2，执行。Freehand 只暴露一个函数工具：bash(command, timeout_s)。默认超时 120 秒，但模型可以指定 1 秒到 86,400 秒——也就是 24 小时。返回 stdout、stderr 和退出码；不带工具直接回复就干净地结束循环。整个动作空间就这些。

为什么用通用执行原语而不是工具集？因为 bash 是图灵完备的，而且模型本来就说得很熟。它可以调用系统工具、用库、写解析器、造领域工具、跑长仿真。它能为问题选择正确的抽象层级，而不是被塞进一个固定词表。静态前缀从 23 个工具降到 1 个，但更重要的变化是：模型可以构造任务需要的抽象。

关键对照是 mini-swe-agent。它也只有一个 bash，也很极简。但它仍然用六步清单固定工作流，并硬编码 30 秒超时。在 Terminal-Bench 4 上，它比 Freehand 低 3.5 个点，成本高 35%。这就把真正的变量隔离出来了：不是工具数量，而是谁控制杠杆。只给 shell、但固定超时，仍然拿走了长任务里最关键的决策。Freehand 可以在一次调用里等 24 分钟；固定超时的 agent 只能轮询，而轮询会成倍放大调用和 token。

**Transition:** The third surface is memory, and this is the most novel interface choice.

-->

---
layout: center
glowSeed: 1019
glowHue: 220
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    02 · Freehand · A3
  </div>
  <h2 class="text-2xl font-bold mb-4">
    Memory is a file the model can edit
  </h2>
  <div class="grid grid-cols-2 gap-4">
    <div class="rounded-2xl border border-white/10 bg-black/30 px-4 py-3">
      <div class="flex items-center gap-2 mb-2">
        <span class="i-ri-file-code-line text-lg text-violet-300"></span>
        <span class="text-[9px] uppercase tracking-wider opacity-40">transcript.json · native message schema</span>
      </div>
      <pre class="text-[9px] leading-[1.55] font-mono">[
  { "role": "user",      "content": "…" },
  { "role": "assistant", "content": "…" },
  <span class="text-rose-300/80">{ "role": "tool",      "content":
      "[stale 78-page log …]" },</span>   <span class="text-rose-300/60">delete</span>
  <span class="text-cyan-300/90">{ "role": "user",      "content": [
      { "type": "image",
        "source": "…base64 screenshot…" } ] }</span>  <span class="text-cyan-300/60">insert</span>
]</pre>
      <div class="mt-2 flex items-center gap-2 text-[8.5px] opacity-35">
        <span class="i-ri-edit-line"></span>
        edited with the same bash call — no special memory tool
      </div>
    </div>
    <div class="space-y-2.5">
      <div class="flex items-start gap-2.5 text-[10px]">
        <span class="i-ri-check-line text-emerald-300 mt-0.5 text-sm"></span>
        <div><span class="text-emerald-200 font-semibold">Native format.</span> <span class="opacity-60">Unedited prefixes still hit the provider’s prompt cache.</span></div>
      </div>
      <div class="flex items-start gap-2.5 text-[10px]">
        <span class="i-ri-scissors-line text-violet-300 mt-0.5 text-sm"></span>
        <div><span class="text-violet-200 font-semibold">Prune, condense, reorganize.</span> <span class="opacity-60">The model curates at subtask boundaries, not at a fixed threshold.</span></div>
      </div>
      <div class="flex items-start gap-2.5 text-[10px]">
        <span class="i-ri-image-line text-cyan-300 mt-0.5 text-sm"></span>
        <div><span class="text-cyan-200 font-semibold">Vision without a vision tool.</span> <span class="opacity-60">Base64-encode a screenshot, insert it as a native image block, delete it later.</span></div>
      </div>
      <div class="flex items-start gap-2.5 text-[10px]">
        <span class="i-ri-history-line text-rose-300 mt-0.5 text-sm"></span>
        <div><span class="text-rose-200 font-semibold">No fixed-threshold compaction.</span> <span class="opacity-60">Short trajectories are left untouched; long ones get sawtooth resets.</span></div>
      </div>
      <div class="mt-2 rounded-xl border border-cyan-400/20 bg-cyan-500/5 px-4 py-3">
        <div class="text-[9px] uppercase tracking-wider text-cyan-200/60 mb-1">on TB-Science · microarch-modeling</div>
        <div class="flex items-end justify-between">
          <div>
            <div class="text-[9px] opacity-45">Codex peak context</div>
            <div class="text-lg font-bold text-rose-200">241.6K</div>
          </div>
          <span class="i-ri-arrow-right-line text-lg opacity-30 mb-2"></span>
          <div class="text-right">
            <div class="text-[9px] opacity-45">Freehand peak</div>
            <div class="text-lg font-bold text-cyan-200">48.7K</div>
          </div>
        </div>
        <div class="text-[8.5px] opacity-40 mt-1">six subtask-boundary resets · 104 turns · $8.60 vs $25.13</div>
      </div>
    </div>
  </div>
</div>
<!--

**English:** The third surface is A3, memory. Instead of delegating memory to a fixed-threshold compactor, Freehand exposes the active conversation history as a mutable JSON file—transcript.json—inside the environment. The model can inspect it, prune it, condense it, or reorganize it using the same bash call it uses for everything else. There is no special memory API and no memory tool.

Two details make this work. First, the transcript uses the provider's native message schema. That matters for caching: unedited prefixes still hit the provider's prompt cache automatically. When the model edits, it trades a partial cache rebuild for permanently lower context volume on every subsequent turn. Second, because the format is native, the model can insert an image block directly—base64-encode a screenshot, put it into the transcript as the provider's native image part, and see it on the next turn. That is vision without a vision tool. It can later prune the image the same way.

There is no fixed threshold and no forced compaction. On short tasks the model leaves history untouched—on AutomationBench, 99.8 percent of tasks have zero context edits. On long tasks it prunes at natural subtask boundaries. The example on the right is TB-Science microarch-modeling: Codex's context climbs monotonically to 241.6K tokens; Freehand resets six times at subtask boundaries, peaks at 48.7K, finishes in 104 turns for $8.60 versus Codex's 114 turns and $25.13. The sawtooth is not a bug; it is the model deciding that a finished subtask's raw logs are no longer worth carrying.

**中文**：第三个面是 A3，记忆。Freehand 不把记忆交给固定阈值的压缩器，而是把当前对话历史作为一个可变的 JSON 文件——transcript.json——放在环境里。模型可以用同一个 bash 调用去查看、剪枝、压缩、重组。没有专门的记忆 API，也没有记忆工具。

两个细节让这件事成立。第一，transcript 用 provider 的原生消息格式。这对缓存很重要：没被编辑的前缀仍然自动命中 prompt cache。模型编辑时，是用一次部分缓存重建，换取之后每一轮永久更低的上下文体积。第二，因为格式是原生的，模型可以直接插入 image block——把截图 base64 编码，作为 provider 原生 image part 放进 transcript，下一轮就能看见。这就是“没有看图工具的视觉能力”。之后也可以用同样方式删掉。

没有固定阈值，也没有强制压缩。短任务上模型根本不碰历史——AutomationBench 上 99.8% 的任务零次上下文编辑。长任务上，它在自然子任务边界剪枝。右边的例子是 TB-Science 的 microarch-modeling：Codex 的上下文单调爬到 241.6K token；Freehand 在子任务边界重置六次，峰值 48.7K，104 轮完成，花 $8.60；Codex 是 114 轮、$25.13。锯齿不是 bug，而是模型判断“已完成的子任务的原始日志不再值得携带”。

**Transition:** Memory and time only work if the model can see the consequences of its choices. That is the meter.

-->

---
layout: center
glowSeed: 1133
glowHue: 170
---
<div class="max-w-3xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    02 · Freehand · the meter
  </div>
  <h2 class="text-2xl font-bold mb-4">
    A meter, not a rulebook
  </h2>
  <div class="rounded-2xl border border-white/10 bg-black/40 px-5 py-4 mb-5">
    <div class="flex items-center gap-2 mb-2 text-[8.5px] uppercase tracking-wider opacity-30">
      <span class="w-2 h-2 rounded-full bg-rose-400/70"></span>
      <span class="w-2 h-2 rounded-full bg-amber-400/70"></span>
      <span class="w-2 h-2 rounded-full bg-emerald-400/70"></span>
      <span class="ml-2">status footer · appended after every turn</span>
    </div>
    <div class="font-mono text-[10.5px] text-cyan-100/85 leading-relaxed break-words">
      [harness] turn <span class="text-white">42</span> | context <span class="text-white">48.7K</span> tokens |
      total in <span class="text-white">1.11M</span> (cached <span class="text-white">0.92M</span>) out <span class="text-white">18K</span> |
      <span class="text-emerald-200">$2.66</span> | <span class="text-white">12.4</span> min elapsed
    </div>
  </div>
  <div class="grid grid-cols-4 gap-3 mb-5">
    <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-3 text-center">
      <span class="i-ri-file-list-line text-lg text-violet-300"></span>
      <div class="text-[9px] uppercase tracking-wider opacity-40 mt-1">context</div>
      <div class="text-[10px] font-semibold mt-0.5">how full</div>
    </div>
    <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-3 text-center">
      <span class="i-ri-coins-line text-lg text-amber-300"></span>
      <div class="text-[9px] uppercase tracking-wider opacity-40 mt-1">tokens</div>
      <div class="text-[10px] font-semibold mt-0.5">how much</div>
    </div>
    <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-3 text-center">
      <span class="i-ri-money-dollar-circle-line text-lg text-emerald-300"></span>
      <div class="text-[9px] uppercase tracking-wider opacity-40 mt-1">cost</div>
      <div class="text-[10px] font-semibold mt-0.5">how expensive</div>
    </div>
    <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-3 text-center">
      <span class="i-ri-time-line text-lg text-cyan-300"></span>
      <div class="text-[9px] uppercase tracking-wider opacity-40 mt-1">time</div>
      <div class="text-[10px] font-semibold mt-0.5">how long</div>
    </div>
  </div>
  <div class="text-center">
    <div class="text-lg text-white/80">It tells the model where it stands.</div>
    <div class="text-lg text-cyan-200 font-semibold">It never tells it what to do.</div>
    <div class="text-[9.5px] opacity-40 mt-2">No thresholds. No policy. No advice.</div>
  </div>
</div>
<!--

**English:** The meter is the enabling condition for the other two freedoms. After every turn, Freehand appends one line: the turn number, the active context size, cumulative input and output tokens with the cached portion, cumulative cost, and elapsed time. That is it. It reports state; it never prescribes action. There are no thresholds, no policy, and no advice.

Why is this essential? Because delegating memory and timeouts without feedback would be reckless. If the model cannot see that its context is filling up, or that this subtask has already cost three dollars, it cannot make a good decision about pruning or waiting. The meter is what turns "freedom" into "informed freedom." It also makes cost-aware behavior possible: the model can decide that a long command is worth waiting for, or that a subtask has become expensive enough to wrap up and checkpoint.

The overhead is negligible—one line per turn. But the information is high-value. This is a different philosophy from a dashboard that alerts the user or a guardrail that interrupts the model. The meter does not decide anything. It gives the model the same situational awareness a careful human operator would have, and then trusts it to act. That is the design principle in one sentence: reports state, never prescribes action.

**中文**：仪表盘是另外两个自由的前提。每一轮之后，Freehand 追加一行：轮次编号、当前上下文大小、累计输入/输出 token（包括缓存部分）、累计成本、已用时间。就这些。它报告状态，从不规定动作。没有阈值，没有策略，也没有建议。

为什么这是必需的？因为把记忆和超时交出去、却不让模型看到后果，是不负责任的。如果模型看不到上下文快满了，或者这个子任务已经花了三美元，它就做不出好的剪枝或等待决定。仪表盘把“自由”变成“有信息的自由”。它也讓成本感知成为可能：模型可以判断一条长命令值得等，或者一个子任务已经够贵、该收尾并 checkpoint。

开销可以忽略——每轮一行。但信息价值很高。这和“给用户报警的仪表盘”或“打断模型的护栏”是不同哲学。它不做任何决定，只给模型一个细心的人类操作者会有的情境意识，然后信任它去行动。一句话：报告状态，从不规定行动。

**Transition:** That is the method. Now the evidence, starting with what was actually tested.

-->

---
layout: center
glowSeed: 1249
glowHue: 250
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence
  </div>
  <h2 class="text-3xl font-bold mb-1">
    11 settings, one harness
  </h2>
  <div class="text-[10px] opacity-45 mb-4">
    Three frontier model families, five cross-domain benchmarks, high reasoning effort.
  </div>
  <div class="grid grid-cols-3 gap-3 mb-4">
    <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3 flex items-center gap-3">
      <span class="i-simple-icons-openai text-2xl text-white/80"></span>
      <div>
        <div class="text-[9px] uppercase tracking-wider opacity-40">OpenAI</div>
        <div class="text-xs font-semibold">GPT-6-astra</div>
        <div class="text-[8.5px] opacity-40">5 benchmarks</div>
      </div>
    </div>
    <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3 flex items-center gap-3">
      <span class="i-simple-icons-anthropic text-2xl text-amber-100/90"></span>
      <div>
        <div class="text-[9px] uppercase tracking-wider opacity-40">Anthropic</div>
        <div class="text-xs font-semibold">Claude Opus 5.5</div>
        <div class="text-[8.5px] opacity-40">5 benchmarks</div>
      </div>
    </div>
    <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3 flex items-center gap-3">
      <span class="i-simple-icons-googlegemini text-2xl text-cyan-200/90"></span>
      <div>
        <div class="text-[9px] uppercase tracking-wider opacity-40">Google</div>
        <div class="text-xs font-semibold">Gemini 4 Carbon</div>
        <div class="text-[8.5px] opacity-40">Terminal-Bench 4</div>
      </div>
    </div>
  </div>
  <div class="grid grid-cols-5 gap-2.5 mb-4">
    <div class="rounded-xl border border-rose-400/20 bg-rose-500/5 px-3 py-3">
      <span class="i-ri-terminal-box-line text-lg text-rose-300"></span>
      <div class="text-[10px] font-semibold mt-1.5">Terminal-Bench 4</div>
      <div class="text-[8.5px] opacity-45 mt-0.5">terminal use</div>
      <div class="text-[9px] font-mono opacity-65 mt-1">63 tasks · 5 rounds</div>
    </div>
    <div class="rounded-xl border border-amber-400/20 bg-amber-500/5 px-3 py-3">
      <span class="i-ri-flask-line text-lg text-amber-300"></span>
      <div class="text-[10px] font-semibold mt-1.5">TB Science</div>
      <div class="text-[8.5px] opacity-45 mt-0.5">scientific computing</div>
      <div class="text-[9px] font-mono opacity-65 mt-1">70 tasks · 3 rounds</div>
    </div>
    <div class="rounded-xl border border-violet-400/20 bg-violet-500/5 px-3 py-3">
      <span class="i-ri-brain-line text-lg text-violet-300"></span>
      <div class="text-[10px] font-semibold mt-1.5">Agents’ Last Exam</div>
      <div class="text-[8.5px] opacity-45 mt-0.5">knowledge work</div>
      <div class="text-[9px] font-mono opacity-65 mt-1">105 tasks · 3 rounds</div>
    </div>
    <div class="rounded-xl border border-cyan-400/20 bg-cyan-500/5 px-3 py-3">
      <span class="i-ri-computer-line text-lg text-cyan-300"></span>
      <div class="text-[10px] font-semibold mt-1.5">OSWorld 2.1</div>
      <div class="text-[8.5px] opacity-45 mt-0.5">computer use</div>
      <div class="text-[9px] font-mono opacity-65 mt-1">108 tasks · 3 rounds</div>
    </div>
    <div class="rounded-xl border border-emerald-400/20 bg-emerald-500/5 px-3 py-3">
      <span class="i-ri-briefcase-line text-lg text-emerald-300"></span>
      <div class="text-[10px] font-semibold mt-1.5">AutomationBench</div>
      <div class="text-[8.5px] opacity-45 mt-0.5">workflow automation</div>
      <div class="text-[9px] font-mono opacity-65 mt-1">600 tasks · 2 rounds</div>
    </div>
  </div>
  <div class="rounded-xl border border-cyan-400/15 bg-cyan-500/5 px-5 py-2.5 text-[10px] opacity-60 text-center">
    The identical Freehand prompt and tool interface is used in every model–benchmark cell — no task- or model-specific tuning.
  </div>
</div>
<!--

**English:** The evaluation covers eleven model-benchmark settings. GPT-6-astra and Claude Opus 5.5 each run five benchmarks; Gemini 4 Carbon runs Terminal-Bench 4. All at high reasoning effort. The benchmarks are deliberately cross-domain: Terminal-Bench 4 is terminal use and systems/security with 63 tasks; Terminal-Bench Science is scientific computing with 70; Agents' Last Exam is research and engineering knowledge work with 105; OSWorld 2.1 is Ubuntu GUI computer use with 108; AutomationBench is enterprise workflow automation with 600. Rounds vary from two to five depending on task count.

The point of this breadth is that the claim is generality, not a single-domain trick. These five domains normally require different agent stacks: a terminal agent, a scientific-computing agent, a knowledge-work agent, a GUI agent, and a workflow agent. Freehand runs all of them through the same bash-only interface and the same two-hundred-word prompt. There is no domain-specific tool and no domain-specific instruction.

OSWorld is the hardest case for this design, because it is GUI. Freehand does not get the desktop MCP server that the other harnesses can use. It operates through bash: it writes pyautogui scripts, takes screenshots, base64-encodes crops into transcript.json, looks at them, and iterates. That is a good stress test: if the uniform interface survives GUI, the generality claim is much stronger. And the same prompt and interface are used in every cell, so there is no per-model or per-task tuning.

**中文**：评测覆盖 11 个模型–基准 setting。GPT-6-astra 和 Claude Opus 5.5 各跑 5 个基准；Gemini 4 Carbon 跑 Terminal-Bench 4。全部用 high reasoning effort。基准刻意跨域：Terminal-Bench 4 是终端使用和系统/安全，63 个任务；Terminal-Bench Science 是科学计算，70 个；Agents' Last Exam 是研究与工程知识工作，105 个；OSWorld 2.1 是 Ubuntu GUI 计算机使用，108 个；AutomationBench 是企业工作流自动化，600 个。轮次根据任务数从 2 到 5 不等。

这个广度的意义在于：论文主张的是通用性，不是单领域技巧。这五类任务通常需要不同的 agent 栈：终端 agent、科学计算 agent、知识工作 agent、GUI agent、工作流 agent。Freehand 用同一个 bash-only 接口、同一份 200 词 prompt 全部跑完。没有领域专用工具，也没有领域专用指令。

OSWorld 是这个设计最难的场景，因为它是 GUI。Freehand 拿不到其他 harness 可以用的桌面 MCP server，只能通过 bash：写 pyautogui 脚本、截图、把裁剪图 base64 编码进 transcript.json、看图、再迭代。这是一个很好的压力测试：如果统一接口能扛住 GUI，通用性主张就强很多。而且每一格都用同一份 prompt 和接口，没有按模型或任务调参。

**Transition:** A broad matrix only matters if the comparison is fair. Here is the protocol.

-->

---
layout: center
glowSeed: 1361
glowHue: 290
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence
  </div>
  <h2 class="text-3xl font-bold mb-4">
    How the comparison was run
  </h2>
  <div class="grid grid-cols-2 gap-4">
    <div class="space-y-2.5">
      <div class="rounded-2xl border border-rose-400/20 bg-rose-500/5 px-4 py-3">
        <div class="flex items-center gap-2 mb-1.5">
          <span class="i-ri-award-line text-lg text-rose-300"></span>
          <span class="font-semibold text-xs text-rose-200">First-party</span>
        </div>
        <div class="text-[10px] opacity-65">Codex · Claude Code · Gemini CLI</div>
        <div class="text-[8.5px] opacity-35 mt-1">Each model’s own co-designed harness</div>
      </div>
      <div class="rounded-2xl border border-amber-400/20 bg-amber-500/5 px-4 py-3">
        <div class="flex items-center gap-2 mb-1.5">
          <span class="i-ri-group-line text-lg text-amber-300"></span>
          <span class="font-semibold text-xs text-amber-200">Third-party</span>
        </div>
        <div class="text-[10px] opacity-65">OpenCode · Pi · DeepSeek Harness</div>
        <div class="text-[8.5px] opacity-35 mt-1">All 10 GPT-6-astra and Opus 5.5 settings</div>
      </div>
      <div class="rounded-2xl border border-violet-400/20 bg-violet-500/5 px-4 py-3">
        <div class="flex items-center gap-2 mb-1.5">
          <span class="i-ri-terminal-line text-lg text-violet-300"></span>
          <span class="font-semibold text-xs text-violet-200">Minimal bash-only</span>
        </div>
        <div class="text-[10px] opacity-65">mini-swe-agent 2.4.6</div>
        <div class="text-[8.5px] opacity-35 mt-1">Terminal-Bench 4 only — the “bash is enough” control</div>
      </div>
    </div>
    <div class="grid grid-cols-2 gap-2.5">
      <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-3">
        <span class="i-ri-refresh-line text-lg text-cyan-300"></span>
        <div class="text-lg font-bold mt-1">191</div>
        <div class="text-[8.5px] opacity-45 leading-snug">evaluation rounds<br>175 main + 16 ablation</div>
      </div>
      <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-3">
        <span class="i-ri-repeat-line text-lg text-cyan-300"></span>
        <div class="text-lg font-bold mt-1">2–5</div>
        <div class="text-[8.5px] opacity-45 leading-snug">independent rounds<br>per benchmark</div>
      </div>
      <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-3">
        <span class="i-ri-server-line text-lg text-cyan-300"></span>
        <div class="text-lg font-bold mt-1">1</div>
        <div class="text-[8.5px] opacity-45 leading-snug">container / VM per task<br>identical limits</div>
      </div>
      <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-3">
        <span class="i-ri-shield-check-line text-lg text-cyan-300"></span>
        <div class="text-lg font-bold mt-1">Official</div>
        <div class="text-[8.5px] opacity-45 leading-snug">verifiers<br>pinned versions</div>
      </div>
      <div class="rounded-xl border border-white/10 bg-white/5 px-3 py-3 col-span-2">
        <div class="flex items-start gap-2.5">
          <span class="i-ri-bar-chart-2-line text-lg text-emerald-300 mt-0.5 shrink-0"></span>
          <div class="text-[9.5px] opacity-65 leading-relaxed">
            <span class="text-white/85 font-semibold">Score</span> (official %) ·
            <span class="text-white/85 font-semibold">cost</span> ($/task at unified list prices) ·
            <span class="text-white/85 font-semibold">normalized net time</span> (excluding API backoff, rescaled for hardware, concurrency, and API drift)
          </div>
        </div>
      </div>
    </div>
  </div>
  <div class="mt-3 text-[9px] opacity-35 text-center">
    On OSWorld 2.1, other harnesses may use the official desktop GUI MCP server; Freehand deliberately uses only bash.
  </div>
</div>
<!--

**English:** There are three groups of baselines. First-party: each model's own harness—Codex for GPT-6-astra, Claude Code for Opus 5.5, Gemini CLI for Gemini 4 Carbon. These are co-designed with the models, so they are the strongest comparison. Third-party: OpenCode, Pi, and DeepSeek Harness, run on all ten GPT-6-astra and Opus settings. And a minimal control: mini-swe-agent 2.4.6 on Terminal-Bench 4, which is bash-only but still prescriptive—the "is bash alone enough?" control.

The protocol is designed to remove confounds. All runs execute in isolated Docker containers or QEMU/KVM virtual machines, managed by Harbor or the benchmark-native runner, with identical CPU, memory, disk, and wall-clock limits across harnesses on the same benchmark. Harnesses are pinned to their latest default versions at evaluation time. Official verifiers score every task. Each benchmark gets two to five independent rounds, for 191 rounds total—175 main-table rounds plus 16 ablation rounds. Metrics are official score, per-task cost at unified list prices, and normalized net time excluding upstream API backoff, rescaled for host hardware, concurrency, and API drift.

Two fairness details matter. First, on OSWorld the other harnesses may use the official desktop GUI MCP server; Freehand deliberately uses only bash. That asymmetry favors the baselines, not Freehand. Second, some baseline usage logs are incomplete, especially Gemini CLI and some Codex/Claude Code trials. Missing baseline tokens can only understate baseline cost, so the reported cost reductions are conservative in Freehand's favor. Harness versions are pinned per benchmark, not globally—for example Codex is 0.153.2 on OSWorld, 0.156.1 on TB4, 0.162.1 elsewhere—but within a benchmark all harnesses see the same version.

**中文**：基线分三组。第一方：每个模型自己的 harness——GPT-6-astra 用 Codex，Opus 5.5 用 Claude Code，Gemini 4 Carbon 用 Gemini CLI。这些是和模型共同设计的，所以是最强对照。第三方：OpenCode、Pi、DeepSeek Harness，在全部 10 个 GPT-6-astra 和 Opus setting 上跑。还有一个极简对照：Terminal-Bench 4 上的 mini-swe-agent 2.4.6，它只有 bash，但仍然规定工作流——用来回答“只给 bash 够不够”。

协议是为了排除混淆。所有 run 在隔离 Docker 容器或 QEMU/KVM 虚拟机里，由 Harbor 或基准原生 runner 管理，同一基准下各 harness 的 CPU、内存、磁盘、墙钟限制相同。harness 固定到评测时的最新默认版本。官方 verifier 评分。每个基准跑 2 到 5 个独立轮次，共 191 轮——175 个主表轮加 16 个消融轮。指标是官方分数、统一 list price 的单任务成本、以及排除 API 退避并归一化硬件/并发/API 漂移后的净时间。

两个公平性细节很重要。第一，OSWorld 上其他 harness 可以用官方桌面 GUI MCP server；Freehand 故意只用 bash。这个不对称对基线有利，不是对 Freehand 有利。第二，部分基线用量日志不完整，尤其是 Gemini CLI 和部分 Codex/Claude Code trial。缺失的基线 token 只会低估基线成本，所以报告的成本降幅对 Freehand 是保守的。harness 版本是“按基准锁定”，不是全局统一——比如 Codex 在 OSWorld 是 0.153.2，TB4 是 0.156.1，其他地方 0.162.1——但同一基准内所有 harness 看到的是同一版本。

**Transition:** With that setup, here is the headline.

-->

---
layout: center
glowSeed: 1477
glowHue: 340
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence
  </div>
  <h2 class="text-3xl font-bold mb-1">
    Better, cheaper, and faster — at once
  </h2>
  <div class="text-[10px] opacity-45 mb-5">
    Across five domains and three frontier model families.
  </div>
  <div class="grid grid-cols-5 gap-2.5 mb-5">
    <div class="rounded-2xl border border-rose-400/20 bg-rose-500/5 px-3 py-4 text-center">
      <span class="i-ri-trophy-line text-xl text-rose-300"></span>
      <div class="text-3xl font-bold text-rose-200 mt-1 leading-none">11/11</div>
      <div class="text-[8.5px] uppercase tracking-wider opacity-45 mt-1.5">highest score</div>
    </div>
    <div class="rounded-2xl border border-amber-400/20 bg-amber-500/5 px-3 py-4 text-center">
      <span class="i-ri-money-dollar-circle-line text-xl text-amber-300"></span>
      <div class="text-3xl font-bold text-amber-200 mt-1 leading-none">11/11</div>
      <div class="text-[8.5px] uppercase tracking-wider opacity-45 mt-1.5">lowest cost</div>
    </div>
    <div class="rounded-2xl border border-violet-400/20 bg-violet-500/5 px-3 py-4 text-center">
      <span class="i-ri-arrow-up-line text-xl text-violet-300"></span>
      <div class="text-3xl font-bold text-violet-200 mt-1 leading-none">+5.1</div>
      <div class="text-[8.5px] uppercase tracking-wider opacity-45 mt-1.5">points vs first-party</div>
    </div>
    <div class="rounded-2xl border border-cyan-400/20 bg-cyan-500/5 px-3 py-4 text-center">
      <span class="i-ri-percent-line text-xl text-cyan-300"></span>
      <div class="text-3xl font-bold text-cyan-200 mt-1 leading-none">−49%</div>
      <div class="text-[8.5px] uppercase tracking-wider opacity-45 mt-1.5">cost per task</div>
    </div>
    <div class="rounded-2xl border border-emerald-400/20 bg-emerald-500/5 px-3 py-4 text-center">
      <span class="i-ri-speed-up-line text-xl text-emerald-300"></span>
      <div class="text-3xl font-bold text-emerald-200 mt-1 leading-none">17–62%</div>
      <div class="text-[8.5px] uppercase tracking-wider opacity-45 mt-1.5">longer for the others</div>
    </div>
  </div>
  <div class="rounded-2xl border border-white/10 bg-white/5 px-6 py-4 text-center">
    <div class="text-lg text-white/85">
      Freehand outscores each model’s <span class="text-rose-200 font-semibold">first-party harness</span>
      in every setting — while charging about <span class="text-cyan-200 font-semibold">half the cost</span>.
    </div>
    <div class="text-[9px] opacity-40 mt-1.5">Macro average over 11 settings · first-party baseline $7.34 → $3.73 per task</div>
  </div>
</div>
<!--

**English:** Here is the headline, and it is deliberately three-dimensional. Freehand has the highest score in all eleven settings and the lowest cost in all eleven. Against first-party harnesses, the macro average is plus 5.1 points and 49 percent lower cost per task. And in the controlled lockstep rerun, each of the other harnesses takes 17 to 62 percent longer.

"Better, cheaper, and faster at once" is an unusual claim. Most harness papers, and most agent work in general, trades accuracy against cost: you spend more tokens to get more accuracy, or you cut cost and lose accuracy. The interesting part of this paper is that all three axes move in the same direction, and there is a mechanism for why. If the presets are pure overhead on frontier models, then removing them should reduce cost and turns while also removing the interference that lowers accuracy. That is exactly what the table and the ablations show.

Do not take the number on faith. The next few slides unpack it: the Pareto figure, the full eleven-setting table, the third-party comparison, and then the mechanism. The 17-to-62 percent figure comes from the fresh five-way lockstep rerun, not from the normalized main table; we will come back to that. And the 49 percent is a macro average over eleven settings, with a range of roughly 30 to 74 percent per setting. The first-party baseline cost is $7.34 per task; Freehand is $3.73.

**中文**：这是标题数字，刻意做成三个维度。Freehand 在 11 个 setting 里分数全部最高，成本全部最低。对第一方 harness，宏平均是 +5.1 分、单任务成本低 49%。在受控 lockstep 重跑里，其他每个 harness 都多花 17% 到 62% 的时间。

“更准、更便宜、更快同时发生”是个不寻常的主张。多数 harness 论文、以及多数 agent 工作，都是在准确率和成本之间取舍：多花 token 换准确率，或者砍成本掉准确率。这篇有意思的地方是三个轴同向移动，而且有机制解释。如果预设在前沿模型上纯粹是开销，那么去掉它应该同时降低成本、减少轮次，并去掉压低准确率的干扰。表格和消融正是这个结果。

不要凭信仰接受这个数字。接下来几页拆开：Pareto 图、完整的 11 setting 表、第三方对比，然后是机制。17% 到 62% 来自全新的五路 lockstep 重跑，不是归一化主表；我们后面会回到这一点。49% 是 11 个 setting 的宏平均，各 setting 大致在 30% 到 74% 之间。第一方基线是每任务 $7.34，Freehand 是 $3.73。

**Transition:** First, the Pareto picture.

-->

---
layout: center
glowSeed: 1591
glowHue: 210
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence
  </div>
  <h2 class="text-2xl font-bold mb-3">
    The frontier Pareto shift
  </h2>
  <div class="rounded-xl bg-white p-2 shadow-2xl">
    <img src="./assets/fig1_teaser.png" alt="Score versus per-task cost for GPT-6-astra and Claude Opus 5.5" class="w-full rounded-lg" />
  </div>
  <div class="mt-3 grid grid-cols-2 gap-4 text-[10px]">
    <div class="rounded-xl border border-white/10 bg-white/5 px-4 py-2.5 flex items-center justify-between">
      <span class="opacity-50">GPT-6-astra · five-benchmark mean</span>
      <span class="font-mono"><span class="text-cyan-200 font-semibold">62.8%</span> · <span class="text-emerald-200">$3.45</span></span>
    </div>
    <div class="rounded-xl border border-white/10 bg-white/5 px-4 py-2.5 flex items-center justify-between">
      <span class="opacity-50">Claude Opus 5.5 · five-benchmark mean</span>
      <span class="font-mono"><span class="text-cyan-200 font-semibold">63.6%</span> · <span class="text-emerald-200">$3.00</span></span>
    </div>
  </div>
  <div class="mt-2 text-[9px] opacity-35 text-center">
    Figure 1 of the paper. Every baseline lies below and to the right: lower score, higher cost.
  </div>
</div>
<!--

**English:** This is the paper's Figure 1. The axes are inverted from the usual Pareto plot: score goes up, per-task cost goes left, on a log scale. The ideal corner is top-left—high score, low cost. Each point is a harness; the shaded region is the area dominated by Freehand. On GPT-6-astra, Freehand sits at 62.8 percent and $3.45 per task. On Claude Opus 5.5, it sits at 63.6 percent and $3.00. Every baseline—Codex, OpenCode, Pi, DeepSeek Harness, Claude Code—is below and to the right: lower score, higher cost.

The visual is useful because it makes the trade-off immediate. You do not need to read a table to see that the red star is alone in the top-left corner. But be careful about what the numbers mean. These are five-benchmark means for each model, not the ten-setting macro average from the previous slide. The costs are per task at list prices; the score is the mean of the five official scores. The shaded region is not a confidence interval; it is the dominated quadrant.

The figure also shows why "a little better and a little cheaper" is not the right read. The gaps are large: on Astra, the next-best score is around 60 percent at roughly twice the cost; on Opus, the comparison harnesses are clustered around 58 to 60 percent at $4 to $6. Freehand is not on the same frontier. The error bars and significance tests are in the appendix; the next few slides give the per-setting detail.

**中文**：这是论文的 Figure 1。坐标和常见的 Pareto 图相反：分数向上，单任务成本向左，成本是对数轴。理想角在左上——高分、低成本。每个点是一个 harness；阴影区是被 Freehand 支配的区域。GPT-6-astra 上，Freehand 是 62.8%、每任务 $3.45；Claude Opus 5.5 上是 63.6%、$3.00。所有基线——Codex、OpenCode、Pi、DeepSeek Harness、Claude Code——都在右下：分数更低、成本更高。

这张图的价值在于让取舍一眼可见。不用读表就能看到红星星独自在左上角。但要注意数字含义：这是每个模型五个基准的均值，不是上一页的 10 setting 宏平均。成本是 list price 的单任务成本；分数是五个官方分数的均值。阴影区不是置信区间，是被支配的象限。

这张图也说明“只好一点、便宜一点”不是正确读法。差距很大：Astra 上，次高分的 harness 大约 60%，成本约两倍；Opus 上，对比 harness 聚在 58% 到 60%、$4 到 $6。Freehand 不在同一条前沿上。误差棒和显著性检验在附录；接下来几页给逐 setting 细节。

**Transition:** The figure is a summary. Here is the full table, setting by setting.

-->

---
layout: center
glowSeed: 1709
glowHue: 195
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence
  </div>
  <h2 class="text-xl font-bold mb-2">
    All 11 settings: Freehand vs the model’s own harness
  </h2>
  <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-2">
    <table class="w-full text-[9px] leading-tight">
      <thead>
        <tr class="text-[8px] uppercase tracking-wider opacity-40 border-b border-white/10">
          <th class="text-left py-1.5 font-normal">Setting</th>
          <th class="text-left py-1.5 font-normal">Model</th>
          <th class="text-left py-1.5 font-normal">First-party</th>
          <th class="text-right py-1.5 font-normal">Score</th>
          <th class="text-right py-1.5 font-normal">Cost / task</th>
          <th class="text-right py-1.5 font-normal">Time (min)</th>
        </tr>
      </thead>
      <tbody class="font-mono">
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">TB4</td><td class="text-white/70">GPT-6-astra</td><td class="opacity-55">Codex</td>
          <td class="text-right"><span class="opacity-45">54.6</span> → <span class="text-cyan-200 font-semibold">57.1</span> <span class="text-emerald-300">+2.5</span></td>
          <td class="text-right"><span class="opacity-45">$5.88</span> → <span class="text-cyan-200 font-semibold">$3.12</span> <span class="text-emerald-300">−47%</span></td>
          <td class="text-right opacity-65">19.0 → 18.7</td>
        </tr>
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">TB4</td><td class="text-white/70">Claude Opus 5.5</td><td class="opacity-55">Claude Code</td>
          <td class="text-right"><span class="opacity-45">54.9</span> → <span class="text-cyan-200 font-semibold">61.9</span> <span class="text-emerald-300">+7.0</span></td>
          <td class="text-right"><span class="opacity-45">$4.91</span> → <span class="text-cyan-200 font-semibold">$3.38</span> <span class="text-emerald-300">−31%</span></td>
          <td class="text-right opacity-65">43.6 → 39.3</td>
        </tr>
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">TB4</td><td class="text-white/70">Gemini 4 Carbon</td><td class="opacity-55">Gemini CLI</td>
          <td class="text-right"><span class="opacity-45">49.5</span> → <span class="text-cyan-200 font-semibold">57.1</span> <span class="text-emerald-300">+7.6</span></td>
          <td class="text-right"><span class="opacity-45">$13.72</span> → <span class="text-cyan-200 font-semibold">$8.76</span> <span class="text-emerald-300">−36%</span></td>
          <td class="text-right opacity-65">108.1 → 107.9</td>
        </tr>
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">TB-Science</td><td class="text-white/70">GPT-6-astra</td><td class="opacity-55">Codex</td>
          <td class="text-right"><span class="opacity-45">58.1</span> → <span class="text-cyan-200 font-semibold">63.8</span> <span class="text-emerald-300">+5.7</span></td>
          <td class="text-right"><span class="opacity-45">$12.99</span> → <span class="text-cyan-200 font-semibold">$7.71</span> <span class="text-emerald-300">−41%</span></td>
          <td class="text-right opacity-65">35.3 → 58.9</td>
        </tr>
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">TB-Science</td><td class="text-white/70">Claude Opus 5.5</td><td class="opacity-55">Claude Code</td>
          <td class="text-right"><span class="opacity-45">54.3</span> → <span class="text-cyan-200 font-semibold">55.2</span> <span class="text-emerald-300">+0.9</span></td>
          <td class="text-right"><span class="opacity-45">$12.86</span> → <span class="text-cyan-200 font-semibold">$8.16</span> <span class="text-emerald-300">−37%</span></td>
          <td class="text-right opacity-65">132.9 → 129.7</td>
        </tr>
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">ALE</td><td class="text-white/70">GPT-6-astra</td><td class="opacity-55">Codex</td>
          <td class="text-right"><span class="opacity-45">63.6</span> → <span class="text-cyan-200 font-semibold">67.5</span> <span class="text-emerald-300">+3.9</span></td>
          <td class="text-right"><span class="opacity-45">$4.45</span> → <span class="text-cyan-200 font-semibold">$1.92</span> <span class="text-emerald-300">−57%</span></td>
          <td class="text-right opacity-65">13.4 → 14.3</td>
        </tr>
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">ALE</td><td class="text-white/70">Claude Opus 5.5</td><td class="opacity-55">Claude Code</td>
          <td class="text-right"><span class="opacity-45">62.2</span> → <span class="text-cyan-200 font-semibold">66.5</span> <span class="text-emerald-300">+4.3</span></td>
          <td class="text-right"><span class="opacity-45">$2.29</span> → <span class="text-cyan-200 font-semibold">$1.16</span> <span class="text-emerald-300">−49%</span></td>
          <td class="text-right opacity-65">31.2 → 25.6</td>
        </tr>
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">OSWorld</td><td class="text-white/70">GPT-6-astra</td><td class="opacity-55">Codex</td>
          <td class="text-right"><span class="opacity-45">68.3</span> → <span class="text-cyan-200 font-semibold">76.2</span> <span class="text-emerald-300">+7.9</span></td>
          <td class="text-right"><span class="opacity-45">$14.94</span> → <span class="text-cyan-200 font-semibold">$3.96</span> <span class="text-emerald-300">−73%</span></td>
          <td class="text-right opacity-65">23.2 → 12.0</td>
        </tr>
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">OSWorld</td><td class="text-white/70">Claude Opus 5.5</td><td class="opacity-55">Claude Code</td>
          <td class="text-right"><span class="opacity-45">74.9</span> → <span class="text-cyan-200 font-semibold">80.1</span> <span class="text-emerald-300">+5.2</span></td>
          <td class="text-right"><span class="opacity-45">$7.49</span> → <span class="text-cyan-200 font-semibold">$2.09</span> <span class="text-emerald-300">−72%</span></td>
          <td class="text-right opacity-65">28.2 → 15.5</td>
        </tr>
        <tr class="border-b border-white/5">
          <td class="py-1 text-white/70">Automation</td><td class="text-white/70">GPT-6-astra</td><td class="opacity-55">Codex</td>
          <td class="text-right"><span class="opacity-45">44.8</span> → <span class="text-cyan-200 font-semibold">49.5</span> <span class="text-emerald-300">+4.7</span></td>
          <td class="text-right"><span class="opacity-45">$0.89</span> → <span class="text-cyan-200 font-semibold">$0.56</span> <span class="text-emerald-300">−37%</span></td>
          <td class="text-right opacity-65">2.2 → 2.0</td>
        </tr>
        <tr>
          <td class="py-1 text-white/70">Automation</td><td class="text-white/70">Claude Opus 5.5</td><td class="opacity-55">Claude Code</td>
          <td class="text-right"><span class="opacity-45">47.9</span> → <span class="text-cyan-200 font-semibold">54.4</span> <span class="text-emerald-300">+6.5</span></td>
          <td class="text-right"><span class="opacity-45">$0.27</span> → <span class="text-cyan-200 font-semibold">$0.19</span> <span class="text-emerald-300">−30%</span></td>
          <td class="text-right opacity-65">1.0 → 0.9</td>
        </tr>
      </tbody>
    </table>
  </div>
  <div class="mt-2 flex items-center justify-between text-[8.5px] opacity-35">
    <span>Score and cost strictly dominate in every row. Time is normalized net agent runtime.</span>
    <span>Freehand fastest on average, not in every cell.</span>
  </div>
</div>
<!--

**English:** This is the complete eleven-setting table. Read it by rows. In every row, the score goes up and the cost goes down. The deltas range from plus 0.9 points on TB-Science with Opus to plus 7.9 points on OSWorld with Astra, and cost reductions from 30 percent on AutomationBench with Opus to 73 percent on OSWorld with Astra. The largest absolute win is OSWorld: plus 7.9 points at 73 percent lower cost on Astra, plus 5.2 points at 72 percent lower cost on Opus. That is the GUI case, where the preset tool loop is the most expensive.

Look at the time column, because it is more mixed. Freehand is faster in most rows, but not all. On TB-Science with Astra it is slower—35.3 to 58.9 minutes—and on ALE with Astra it is slightly slower, 13.4 to 14.3. The paper is explicit about this: Freehand is fastest on average, not in every cell. The TB-Science case is informative: Freehand runs long scientific jobs synchronously, waiting for the result, instead of polling or time-slicing. That can increase wall-clock even while reducing calls and cost. The normalized net time still favors Freehand on average, and the controlled lockstep confirms it.

Two caveats. First, the score and cost columns strictly dominate in every row, but the time column does not; do not overclaim. Second, the cost is at unified list prices, and some baseline logs are incomplete, so the cost reductions are conservative. The table is the paper's Table 2; per-round means and standard deviations are in Appendix D.

**中文**：这是完整的 11 setting 表。按行读。每一行分数都升、成本都降。分数增益从 Opus 在 TB-Science 的 +0.9，到 Astra 在 OSWorld 的 +7.9；成本降幅从 Opus 在 AutomationBench 的 30%，到 Astra 在 OSWorld 的 73%。绝对收益最大的是 OSWorld：Astra +7.9 分、成本低 73%；Opus +5.2 分、成本低 72%。这正是 GUI 场景，预设工具循环最贵的地方。

看时间列，因为它更混合。Freehand 在大多数行更快，但不是全部。TB-Science Astra 上它更慢——35.3 到 58.9 分钟；ALE Astra 上略慢，13.4 到 14.3。论文明确说了：Freehand 平均最快，不是每一格都最快。TB-Science 这个例子很有信息量：Freehand 同步跑长科学计算、等结果，而不是轮询或时间切片。这会增加墙钟时间，即使调用数和成本下降。归一化净时间平均仍然有利于 Freehand，受控 lockstep 也确认了这一点。

两个注意点。第一，分数和成本列每一行都严格占优，但时间列不是；不要过度声称。第二，成本是统一 list price，部分基线日志不完整，所以成本降幅是保守的。这张表是论文 Table 2；逐轮均值和标准差在附录 D。

**Transition:** The first-party harnesses are the main comparison. What about the third-party field?

-->

---
layout: center
glowSeed: 1823
glowHue: 260
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence
  </div>
  <h2 class="text-2xl font-bold mb-1">
    The third-party field does not close the gap
  </h2>
  <div class="text-[10px] opacity-45 mb-4">
    Mean over the 10 GPT-6-astra and Claude Opus 5.5 settings.
  </div>
  <div class="grid grid-cols-5 gap-3 mb-4">
    <div class="rounded-2xl border border-cyan-400/25 bg-cyan-500/10 px-3 py-3 text-center">
      <span class="i-ri-terminal-box-line text-lg text-cyan-300"></span>
      <div class="text-[10px] font-semibold text-cyan-200 mt-1">Freehand</div>
      <div class="text-2xl font-bold text-cyan-100 mt-1">63.2</div>
      <div class="text-[9px] font-mono opacity-55">$3.23 · 31.7 min</div>
    </div>
    <div class="rounded-2xl border border-rose-400/15 bg-rose-500/5 px-3 py-3 text-center">
      <span class="i-ri-award-line text-lg text-rose-300"></span>
      <div class="text-[10px] font-semibold text-rose-200 mt-1">First-party</div>
      <div class="text-2xl font-bold text-white/75 mt-1">58.4</div>
      <div class="text-[9px] font-mono opacity-55">$6.70 · 33.0 min</div>
    </div>
    <div class="rounded-2xl border border-white/10 bg-white/5 px-3 py-3 text-center">
      <span class="i-simple-icons-pi text-lg text-white/70"></span>
      <div class="text-[10px] font-semibold mt-1">Pi</div>
      <div class="text-2xl font-bold text-white/75 mt-1">59.3</div>
      <div class="text-[9px] font-mono opacity-55">$4.49 · 36.5 min</div>
    </div>
    <div class="rounded-2xl border border-white/10 bg-white/5 px-3 py-3 text-center">
      <span class="i-simple-icons-opencode text-lg text-white/70"></span>
      <div class="text-[10px] font-semibold mt-1">OpenCode</div>
      <div class="text-2xl font-bold text-white/75 mt-1">56.8</div>
      <div class="text-[9px] font-mono opacity-55">$5.16 · 32.0 min</div>
    </div>
    <div class="rounded-2xl border border-white/10 bg-white/5 px-3 py-3 text-center">
      <span class="i-simple-icons-deepseek text-lg text-white/70"></span>
      <div class="text-[10px] font-semibold mt-1">DeepSeek</div>
      <div class="text-2xl font-bold text-white/75 mt-1">57.4</div>
      <div class="text-[9px] font-mono opacity-55">$12.76 · 35.1 min</div>
    </div>
  </div>
  <div class="rounded-2xl border border-violet-400/20 bg-violet-500/5 px-5 py-4 flex items-start gap-4">
    <span class="i-ri-terminal-line text-2xl text-violet-300 shrink-0 mt-0.5"></span>
    <div>
      <div class="text-xs font-semibold text-violet-200 mb-1">
        Bash alone is not the explanation.
      </div>
      <div class="text-[10px] opacity-65 leading-relaxed">
        mini-swe-agent also exposes only bash, but still fixes the workflow and the timeout.
        On Terminal-Bench 4 it trails Freehand by <span class="text-rose-200 font-semibold">3.5 points</span>
        at <span class="text-rose-200 font-semibold">35% higher cost</span>
        (<span class="font-mono">53.7% / $4.21</span> vs <span class="font-mono text-cyan-200">57.1% / $3.12</span>).
      </div>
    </div>
  </div>
  <div class="mt-3 text-[9px] opacity-35 text-center">
    Freehand strictly dominates every third-party harness on both score and cost in every setting.
  </div>
</div>
<!--

**English:** The third-party comparison is the ten GPT-6-astra and Claude Opus 5.5 settings, averaged. Freehand is 63.2 percent at $3.23 per task and 31.7 minutes. The first-party group—Codex, Claude Code, Gemini CLI—is 58.4 at $6.70 and 33.0 minutes. Pi is 59.3 at $4.49 and 36.5 minutes. OpenCode is 56.8 at $5.16 and 32.0 minutes. DeepSeek Harness is 57.4 at $12.76 and 35.1 minutes.

Freehand strictly dominates every third-party harness on both score and cost in every setting. That is a strong statement: it is not just "on average"; the paper reports row-by-row dominance. The cost gap is especially large against DeepSeek Harness, which uses sub-agents and workflow orchestration and ends up around four times the cost. Pi is the cheapest of the third-party group but still carries file-tool rules and threshold compaction; it is about 4 points behind Freehand at 39 percent higher cost.

The key control is at the bottom. mini-swe-agent also exposes only bash. But it keeps a six-step SWE checklist and a hardcoded 30-second timeout. On Terminal-Bench 4 it scores 53.7 at $4.21, versus Freehand's 57.1 at $3.12—3.5 points lower at 35 percent higher cost, with nearly double the cross-round standard deviation. So "bash alone" is not the explanation. The explanation is bash plus model control over workflow, timeouts, and memory. That is the difference between removing a tool and returning a lever.

**中文**：第三方对比是 10 个 GPT-6-astra 和 Claude Opus 5.5 setting 的均值。Freehand 是 63.2%、每任务 $3.23、31.7 分钟。第一方组——Codex、Claude Code、Gemini CLI——是 58.4、$6.70、33.0 分钟。Pi 是 59.3、$4.49、36.5 分钟。OpenCode 是 56.8、$5.16、32.0 分钟。DeepSeek Harness 是 57.4、$12.76、35.1 分钟。

Freehand 在分数和成本上严格支配每一个第三方 harness，而且是每个 setting 都如此。这个说法很强：不是“平均而言”，论文报告的是逐行支配。对 DeepSeek Harness 的成本差距尤其大，它用子 agent 和工作流编排，成本大约是四倍。Pi 是第三方里最便宜的，但仍然带文件工具规则和阈值压缩；它比 Freehand 低约 4 分，成本高 39%。

关键对照在底部。mini-swe-agent 也只有 bash，但它保留六步 SWE 清单和硬编码 30 秒超时。TB4 上它 53.7 分、$4.21；Freehand 57.1 分、$3.12——低 3.5 分、成本高 35%，跨轮标准差近乎翻倍。所以“只给 bash”不是解释。解释是“bash 加上模型对工作流、超时、记忆的控制”。这就是“删掉工具”和“把杠杆还回去”的区别。

**Transition:** The strongest test of the thesis is not the average. It is the reversal across model tiers.

-->

---
layout: center
glowSeed: 1937
glowHue: 350
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence · the central test
  </div>
  <h2 class="text-2xl font-bold mb-1">
    The reversal: from crutch to cage
  </h2>
  <div class="text-[10px] opacity-45 mb-4">
    Terminal-Bench 4 · five rounds per bar · the identical 63 tasks.
  </div>
  <div class="grid grid-cols-2 gap-7">
    <div>
      <div class="flex items-center gap-2 mb-3">
        <span class="i-ri-shield-check-line text-lg text-rose-300"></span>
        <span class="text-[10px] font-semibold text-rose-200 uppercase tracking-wider">Weaker models · first-party wins</span>
      </div>
      <div class="mb-3">
        <div class="flex justify-between text-[9px] mb-1"><span>GPT-6 Sol</span><span class="text-rose-200 font-mono">Codex +5.7</span></div>
        <div class="flex items-center gap-1.5 mb-1">
          <span class="w-9 text-[7.5px] opacity-40">Codex</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-white/30" style="width:49.9%"></div></div>
          <span class="w-7 text-[8px] font-mono opacity-45">34.9</span>
        </div>
        <div class="flex items-center gap-1.5">
          <span class="w-9 text-[7.5px] text-cyan-300/60">FH</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-cyan-400/70" style="width:41.7%"></div></div>
          <span class="w-7 text-[8px] font-mono text-cyan-200/70">29.2</span>
        </div>
      </div>
      <div class="mb-3">
        <div class="flex justify-between text-[9px] mb-1"><span>Claude Sonnet 5.5</span><span class="text-rose-200 font-mono">Claude Code +6.7</span></div>
        <div class="flex items-center gap-1.5 mb-1">
          <span class="w-9 text-[7.5px] opacity-40">Claude</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-white/30" style="width:59.4%"></div></div>
          <span class="w-7 text-[8px] font-mono opacity-45">41.6</span>
        </div>
        <div class="flex items-center gap-1.5">
          <span class="w-9 text-[7.5px] text-cyan-300/60">FH</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-cyan-400/70" style="width:49.9%"></div></div>
          <span class="w-7 text-[8px] font-mono text-cyan-200/70">34.9</span>
        </div>
      </div>
      <div>
        <div class="flex justify-between text-[9px] mb-1"><span>DeepSeek V4.1 Flash</span><span class="text-rose-200 font-mono">DeepSeek Harness +5.1</span></div>
        <div class="flex items-center gap-1.5 mb-1">
          <span class="w-9 text-[7.5px] opacity-40">DSH</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-white/30" style="width:41.3%"></div></div>
          <span class="w-7 text-[8px] font-mono opacity-45">28.9</span>
        </div>
        <div class="flex items-center gap-1.5">
          <span class="w-9 text-[7.5px] text-cyan-300/60">FH</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-cyan-400/70" style="width:34%"></div></div>
          <span class="w-7 text-[8px] font-mono text-cyan-200/70">23.8</span>
        </div>
      </div>
    </div>
    <div class="border-l border-white/10 pl-7">
      <div class="flex items-center gap-2 mb-3">
        <span class="i-ri-rocket-line text-lg text-cyan-300"></span>
        <span class="text-[10px] font-semibold text-cyan-200 uppercase tracking-wider">Frontier · Freehand wins</span>
      </div>
      <div class="mb-3">
        <div class="flex justify-between text-[9px] mb-1"><span>GPT-6-astra</span><span class="text-cyan-200 font-mono">Freehand +2.5</span></div>
        <div class="flex items-center gap-1.5 mb-1">
          <span class="w-9 text-[7.5px] opacity-40">Codex</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-white/30" style="width:78%"></div></div>
          <span class="w-7 text-[8px] font-mono opacity-45">54.6</span>
        </div>
        <div class="flex items-center gap-1.5">
          <span class="w-9 text-[7.5px] text-cyan-300/60">FH</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-cyan-400/80" style="width:81.6%"></div></div>
          <span class="w-7 text-[8px] font-mono text-cyan-200">57.1</span>
        </div>
      </div>
      <div class="mb-3">
        <div class="flex justify-between text-[9px] mb-1"><span>Claude Opus 5.5</span><span class="text-cyan-200 font-mono">Freehand +7.0</span></div>
        <div class="flex items-center gap-1.5 mb-1">
          <span class="w-9 text-[7.5px] opacity-40">Claude</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-white/30" style="width:78.4%"></div></div>
          <span class="w-7 text-[8px] font-mono opacity-45">54.9</span>
        </div>
        <div class="flex items-center gap-1.5">
          <span class="w-9 text-[7.5px] text-cyan-300/60">FH</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-cyan-400/80" style="width:88.4%"></div></div>
          <span class="w-7 text-[8px] font-mono text-cyan-200">61.9</span>
        </div>
      </div>
      <div>
        <div class="flex justify-between text-[9px] mb-1"><span>Gemini 4 Carbon</span><span class="text-cyan-200 font-mono">Freehand +7.6</span></div>
        <div class="flex items-center gap-1.5 mb-1">
          <span class="w-9 text-[7.5px] opacity-40">GCLI</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-white/30" style="width:70.7%"></div></div>
          <span class="w-7 text-[8px] font-mono opacity-45">49.5</span>
        </div>
        <div class="flex items-center gap-1.5">
          <span class="w-9 text-[7.5px] text-cyan-300/60">FH</span>
          <div class="flex-1 h-2 rounded-full bg-white/5"><div class="h-full rounded-full bg-cyan-400/80" style="width:81.6%"></div></div>
          <span class="w-7 text-[8px] font-mono text-cyan-200">57.1</span>
        </div>
      </div>
    </div>
  </div>
  <div class="mt-4 flex items-center justify-between gap-6 text-[9px] opacity-40">
    <div class="flex items-center gap-3">
      <span class="flex items-center gap-1.5"><span class="w-3 h-2 rounded-full bg-white/30"></span>first-party harness</span>
      <span class="flex items-center gap-1.5"><span class="w-3 h-2 rounded-full bg-cyan-400/80"></span>Freehand</span>
    </div>
    <span>A paired difference-in-differences test on the same 63 tasks confirms the reversal.</span>
  </div>
</div>
<!--

**English:** This is the central falsifiable prediction, and the cleanest evidence for the thesis. On Terminal-Bench 4, same 63 tasks, five rounds per bar. On the left, three weaker models from three different families, each paired with its own first-party harness. First-party wins in all three: Codex beats Freehand by 5.7 points on GPT-6 Sol, Claude Code by 6.7 on Claude Sonnet 5.5, DeepSeek Harness by 5.1 on DeepSeek V4.1 Flash. On the right, three frontier models. The order reverses: Freehand beats Codex by 2.5 on GPT-6-astra, Claude Code by 7.0 on Opus 5.5, and Gemini CLI by 7.6 on Gemini 4 Carbon.

The striking part is that the same harness family changes sign depending only on model tier. The exact same DeepSeek Harness that helps DeepSeek V4.1 Flash by 5.1 points trails Freehand by 6.0 points on GPT-6-astra and 4.4 on Opus. That rules out the explanation "DeepSeek Harness is just a weak implementation." It is the same implementation in both cases; what changes is the model. The paper also runs a paired difference-in-differences test on the identical 63 tasks to formalize the interaction, and it confirms the reversal.

This is why the thesis is not "Freehand is always better." It is "the value of a preset depends on capability." For a weaker model, the preset prevents errors it cannot avoid; for a frontier model, it overrides decisions the model can make better. If you take one slide as the empirical core, take this one. The ablation slide then shows which preset causes the effect, and the case studies show how.

**中文**：这是核心的可证伪预测，也是对论点最干净的支持。Terminal-Bench 4，同样的 63 个任务，每个条形 5 轮。左边是三个不同家族的弱模型，各自配自己的第一方 harness。三个都是第一方赢：Codex 在 GPT-6 Sol 上赢 5.7 分，Claude Code 在 Sonnet 5.5 上赢 6.7，DeepSeek Harness 在 V4.1 Flash 上赢 5.1。右边是三个前沿模型，顺序完全反转：Freehand 在 GPT-6-astra 上赢 Codex 2.5 分，在 Opus 5.5 上赢 Claude Code 7.0，在 Gemini 4 Carbon 上赢 Gemini CLI 7.6。

最引人注目的是：同一类 harness 只随模型档位改变符号。同一个 DeepSeek Harness，在 V4.1 Flash 上帮忙 +5.1，在 GPT-6-astra 上却输给 Freehand 6.0，在 Opus 上输 4.4。这排除了“DeepSeek Harness 实现太弱”的解释——两种情况是同一个实现，变的是模型。论文还在同样的 63 个任务上做了配对双重差分，形式化这个交互，确认了反转。

这就是为什么论点不是“Freehand 永远更好”，而是“预设的价值取决于能力”。对弱模型，预设防住它防不住的错误；对前沿模型，它覆盖了模型能做得更好的决定。如果只记一页证据，记这一页。消融页说明是哪种预设造成这个效果，案例页说明它是怎么发生的。

**Transition:** If the mechanism is real, it should show up in the cost structure too.

-->

---
layout: center
glowSeed: 2053
glowHue: 230
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence
  </div>
  <h2 class="text-2xl font-bold mb-1">
    Why cheaper: the context bill collapses
  </h2>
  <div class="text-[10px] opacity-45 mb-4">
    Cumulative input tokens per task, averaged over rounds. Lower is better.
  </div>
  <div class="rounded-2xl border border-white/10 bg-white/5 px-5 py-3">
    <div class="flex items-center gap-3 text-[8px] uppercase tracking-wider opacity-35 mb-1.5">
      <span class="w-32">setting · model</span>
      <span class="flex-1">bar = first-party token volume · cyan = what Freehand uses</span>
      <span class="w-24 text-right">million tokens</span>
      <span class="w-10 text-right">change</span>
    </div>
    <div class="space-y-3 text-[9.5px]">
      <div class="flex items-center gap-3">
        <div class="w-32 opacity-60">OSWorld · Astra</div>
        <div class="flex-1 h-4 rounded-full bg-rose-400/20 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-cyan-500 to-cyan-300" style="width:8.8%"></div>
        </div>
        <div class="w-24 text-right font-mono"><span class="opacity-40">12.66</span> → <span class="text-cyan-200">1.11</span></div>
        <div class="w-10 text-right font-mono text-emerald-300">−91%</div>
      </div>
      <div class="flex items-center gap-3">
        <div class="w-32 opacity-60">OSWorld · Opus</div>
        <div class="flex-1 h-4 rounded-full bg-rose-400/20 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-cyan-500 to-cyan-300" style="width:25.5%"></div>
        </div>
        <div class="w-24 text-right font-mono"><span class="opacity-40">8.44</span> → <span class="text-cyan-200">2.15</span></div>
        <div class="w-10 text-right font-mono text-emerald-300">−75%</div>
      </div>
      <div class="flex items-center gap-3">
        <div class="w-32 opacity-60">TB-Science · Opus</div>
        <div class="flex-1 h-4 rounded-full bg-rose-400/20 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-cyan-500 to-cyan-300" style="width:36.3%"></div>
        </div>
        <div class="w-24 text-right font-mono"><span class="opacity-40">24.54</span> → <span class="text-cyan-200">8.92</span></div>
        <div class="w-10 text-right font-mono text-emerald-300">−64%</div>
      </div>
      <div class="flex items-center gap-3">
        <div class="w-32 opacity-60">ALE · Astra</div>
        <div class="flex-1 h-4 rounded-full bg-rose-400/20 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-cyan-500 to-cyan-300" style="width:21.9%"></div>
        </div>
        <div class="w-24 text-right font-mono"><span class="opacity-40">2.70</span> → <span class="text-cyan-200">0.59</span></div>
        <div class="w-10 text-right font-mono text-emerald-300">−78%</div>
      </div>
      <div class="flex items-center gap-3">
        <div class="w-32 opacity-60">TB4 · Astra</div>
        <div class="flex-1 h-4 rounded-full bg-rose-400/20 overflow-hidden">
          <div class="h-full rounded-full bg-gradient-to-r from-cyan-500 to-cyan-300" style="width:29.8%"></div>
        </div>
        <div class="w-24 text-right font-mono"><span class="opacity-40">3.32</span> → <span class="text-cyan-200">0.99</span></div>
        <div class="w-10 text-right font-mono text-emerald-300">−70%</div>
      </div>
    </div>
  </div>
  <div class="mt-3 text-[9px] opacity-40 text-center">
    44–91% fewer cumulative input tokens across all 11 settings · AutomationBench: 51–67% with only 14 turns.
  </div>
</div>
<!--

**English:** This chart explains the cost side. Each row is one setting; the full-width bar is the first-party harness's cumulative input-token volume, and the cyan portion is what Freehand uses. The numbers on the right are absolute millions of tokens and the percentage change. OSWorld Astra: 12.66 million down to 1.11, 91 percent fewer. OSWorld Opus: 8.44 to 2.15, 75 percent fewer. TB-Science Opus: 24.54 to 8.92, 64 percent fewer. ALE Astra: 2.70 to 0.59, 78 percent fewer. TB4 Astra: 3.32 to 0.99, 70 percent fewer. Across all eleven settings, cumulative input tokens fall by 44 to 91 percent.

Why does this happen? Four mechanisms, all of which we have already seen. The static prefix is 93 to 98 percent smaller, so every turn is cheaper. The model writes scripts instead of chaining tool calls, so there are fewer turns. It waits instead of polling, so there are no polling loops. And it edits its own transcript, so stale outputs are not re-sent. On OSWorld the effect is largest because the entire GUI tool loop disappears; on AutomationBench, where tasks are only about 14 turns, the reduction is 51 to 67 percent simply because each turn is leaner.

One clarification: these are cumulative input tokens, not peak context window. Cumulative input is what drives API cost, because every turn re-sends the active context. Peak context is a different metric, shown on the memory slide. Also, context editing does cause a partial cache rebuild, but the paper argues the permanent reduction in context volume outweighs it on long horizons; on short tasks the model does not edit at all, so there is no rebuild cost.

**中文**：这张图解释成本侧。每一行是一个 setting；整条宽度是第一方 harness 的累计输入 token 量，青色部分是 Freehand 使用的量。右边的数字是绝对百万 token 和变化百分比。OSWorld Astra：1266 万降到 111 万，少 91%。OSWorld Opus：844 万降到 215 万，少 75%。TB-Science Opus：2454 万降到 892 万，少 64%。ALE Astra：270 万降到 59 万，少 78%。TB4 Astra：332 万降到 99 万，少 70%。全部 11 个 setting，累计输入 token 下降 44% 到 91%。

为什么会这样？四个机制，前面都见过。静态前缀小 93% 到 98%，所以每一轮都更便宜。模型写脚本而不是串工具调用，所以轮次更少。它等待而不是轮询，所以没有轮询循环。它编辑自己的 transcript，所以旧输出不会被重发。OSWorld 效果最大，因为整个 GUI 工具循环消失了；AutomationBench 只有约 14 轮，降幅也有 51% 到 67%，纯粹因为每轮更精简。

澄清一点：这是累计输入 token，不是峰值上下文窗口。API 成本由累计输入驱动，因为每一轮都要重发当前上下文。峰值上下文是另一个指标，在记忆页展示。另外，编辑上下文确实会导致部分缓存重建，但论文认为在长任务上，上下文体积的永久下降超过重建成本；短任务上模型根本不编辑，所以没有重建成本。

**Transition:** The token story explains cost. The ablations explain which preset actually causes the damage.

-->

---
layout: center
glowSeed: 2161
glowHue: 320
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence · mechanism
  </div>
  <h2 class="text-2xl font-bold mb-1">
    Ablations: which preset actually costs you
  </h2>
  <div class="text-[10px] opacity-45 mb-4">
    One change at a time, inside the same Freehand loop. GPT-6-astra.
  </div>
  <div class="grid grid-cols-3 gap-3 mb-4">
    <div class="rounded-2xl border border-violet-400/20 bg-violet-500/5 px-4 py-4">
      <div class="flex items-center justify-between mb-2">
        <span class="i-ri-history-line text-xl text-violet-300"></span>
        <span class="text-[8px] uppercase tracking-wider opacity-35">A3 only</span>
      </div>
      <div class="text-[11px] font-semibold text-violet-200 mb-2 leading-snug">
        Swap memory self-management for 90% auto-compaction
      </div>
      <div class="text-[9.5px] opacity-60 leading-relaxed mb-2">
        Accuracy statistically unchanged on ALE and TB4.
      </div>
      <div class="rounded-lg bg-black/25 px-3 py-2 font-mono text-[9.5px]">
        <div class="flex justify-between"><span class="opacity-45">ALE cost</span><span class="text-rose-200">+19%</span></div>
        <div class="flex justify-between"><span class="opacity-45">TB4 cost</span><span class="text-rose-200">+7%</span></div>
      </div>
    </div>
    <div class="rounded-2xl border border-rose-400/20 bg-rose-500/5 px-4 py-4">
      <div class="flex items-center justify-between mb-2">
        <span class="i-ri-tools-line text-xl text-rose-300"></span>
        <span class="text-[8px] uppercase tracking-wider opacity-35">A1 + A2</span>
      </div>
      <div class="text-[11px] font-semibold text-rose-200 mb-2 leading-snug">
        Restore Codex’s prompt and specialized toolset
      </div>
      <div class="text-[9.5px] opacity-60 leading-relaxed mb-2">
        Accuracy falls on both benchmarks; cost rises sharply.
      </div>
      <div class="rounded-lg bg-black/25 px-3 py-2 font-mono text-[9.5px]">
        <div class="flex justify-between"><span class="opacity-45">ALE</span><span class="text-rose-200">−3.8 pp · +68%</span></div>
        <div class="flex justify-between"><span class="opacity-45">TB4</span><span class="text-rose-200">−2.5 pp · +53%</span></div>
      </div>
    </div>
    <div class="rounded-2xl border border-amber-400/20 bg-amber-500/5 px-4 py-4">
      <div class="flex items-center justify-between mb-2">
        <span class="i-ri-terminal-line text-xl text-amber-300"></span>
        <span class="text-[8px] uppercase tracking-wider opacity-35">bash-only control</span>
      </div>
      <div class="text-[11px] font-semibold text-amber-200 mb-2 leading-snug">
        Use mini-swe-agent: bash, but fixed workflow and timeout
      </div>
      <div class="text-[9.5px] opacity-60 leading-relaxed mb-2">
        Nearly double the cross-round standard deviation.
      </div>
      <div class="rounded-lg bg-black/25 px-3 py-2 font-mono text-[9.5px]">
        <div class="flex justify-between"><span class="opacity-45">TB4 score</span><span class="text-rose-200">−3.5 pp</span></div>
        <div class="flex justify-between"><span class="opacity-45">TB4 cost</span><span class="text-rose-200">+35%</span></div>
      </div>
    </div>
  </div>
  <div class="rounded-xl border border-white/10 bg-white/5 px-5 py-3 text-center text-[10px] opacity-65">
    The prescriptive prompt and tool suite are the primary driver of
    <span class="text-rose-200">score loss</span> and <span class="text-rose-200">cost inflation</span>.
  </div>
</div>
<!--

**English:** This is the causal core. Three single-variable changes, all inside the same Freehand loop, all on GPT-6-astra. First, replace memory self-management with 90 percent threshold auto-compaction. Accuracy is statistically unchanged—67.7 versus 67.5 on ALE, 56.8 versus 57.1 on TB4—but cost rises 19 percent on ALE and 7 percent on TB4. So A3 freedom is primarily a cost optimization on long horizons, not an accuracy driver. That is an important decomposition: memory self-management buys dollars, not points.

Second, restore Codex's system prompt and specialized toolset while keeping Freehand's loop and memory. Accuracy falls by 3.8 points on ALE and 2.5 on TB4, while cost rises 68 percent and 53 percent. This is the key result: the prescriptive prompt and tool suite are the primary driver of both score loss and cost inflation. Removing them is what buys the accuracy gain, not some incidental runner difference.

Third, use mini-swe-agent—bash-only, but with a fixed six-step workflow and a 30-second timeout. It loses 3.5 points at 35 percent higher cost, with nearly double the standard deviation. So bash alone is not enough; the control over workflow and time matters. Taken together, the ablations say: A1 and A2 freedom buy the score, A2 and A3 freedom buy the cost, and A3 alone is a long-horizon cost optimization. The paper also runs an equivalence test to support "accuracy unchanged" for the A3 ablation, rather than treating a non-significant difference as proof.

**中文**：这是因果核心。三个单变量改动，都在同一个 Freehand 循环里，都是 GPT-6-astra。第一，把记忆自管理换成 90% 阈值自动压缩。准确率统计上不变——ALE 67.7 对 67.5，TB4 56.8 对 57.1——但成本在 ALE 上升 19%，TB4 上升 7%。所以 A3 自由主要是长任务上的成本优化，不是准确率驱动。这个分解很重要：记忆自管理买的是美元，不是分数。

第二，保留 Freehand 的循环和记忆，把 Codex 的系统 prompt 和专用工具集加回来。准确率在 ALE 掉 3.8 分、TB4 掉 2.5 分，成本涨 68% 和 53%。这是关键结果：规定性 prompt 和工具集，是掉分和涨价的共同主因。去掉它们才是准确率收益的来源，不是某个 runner 的偶然差异。

第三，用 mini-swe-agent——只有 bash，但固定六步工作流和 30 秒超时。它低 3.5 分、成本高 35%，标准差近乎翻倍。所以只有 bash 不够；对工作流和时间的控制才重要。合起来，消融说明：A1/A2 的自由买分数，A2/A3 的自由买成本，A3 单独是长任务成本优化。论文还做了等价性检验来支持 A3 消融的“准确率不变”，而不是把不显著当成证明。

**Transition:** Those ablations tell us what causes the gains. The trajectories tell us how the model behaves differently.

-->

---
layout: center
glowSeed: 2273
glowHue: 200
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    03 · Evidence · mechanism
  </div>
  <h2 class="text-2xl font-bold mb-1">
    What changes in the trajectory
  </h2>
  <div class="text-[10px] opacity-45 mb-4">
    Request-level logs, across benchmarks and model families.
  </div>
  <div class="grid grid-cols-3 gap-3.5 mb-4">
    <div class="rounded-2xl border border-cyan-400/20 bg-cyan-500/5 px-4 py-4">
      <div class="flex items-center justify-between mb-2">
        <span class="i-ri-code-s-slash-line text-xl text-cyan-300"></span>
        <span class="text-[8px] uppercase tracking-wider opacity-35">execution</span>
      </div>
      <div class="text-2xl font-bold text-cyan-200 leading-none">85.1%</div>
      <div class="text-[9px] opacity-45 mt-1">vs 51.5% in Codex</div>
      <div class="text-[9.5px] opacity-60 leading-relaxed mt-2">
        of calls execute multi-stage pipelines or bespoke Python scripts, not single wrapped operations. ALE, GPT-6-astra.
      </div>
    </div>
    <div class="rounded-2xl border border-rose-400/20 bg-rose-500/5 px-4 py-4">
      <div class="flex items-center justify-between mb-2">
        <span class="i-ri-timer-line text-xl text-rose-300"></span>
        <span class="text-[8px] uppercase tracking-wider opacity-35">pacing</span>
      </div>
      <div class="text-2xl font-bold text-rose-200 leading-none">11.6 → 0</div>
      <div class="text-[9px] opacity-45 mt-1">PTY polls per task in Codex vs Freehand</div>
      <div class="text-[9.5px] opacity-60 leading-relaxed mt-2">
        ALE. Claude Code also injects 38–199 runtime reminders per task, roughly doubling turns at matched command counts.
      </div>
    </div>
    <div class="rounded-2xl border border-violet-400/20 bg-violet-500/5 px-4 py-4">
      <div class="flex items-center justify-between mb-2">
        <span class="i-ri-scissors-line text-xl text-violet-300"></span>
        <span class="text-[8px] uppercase tracking-wider opacity-35">memory</span>
      </div>
      <div class="text-2xl font-bold text-violet-200 leading-none">0.2 → 92%</div>
      <div class="text-[9px] opacity-45 mt-1">context-edit rate, short → long horizon</div>
      <div class="text-[9.5px] opacity-60 leading-relaxed mt-2">
        AutomationBench → TB-Science → OSWorld 2.1, with no prompt rule telling the model when to prune.
      </div>
    </div>
  </div>
  <div class="rounded-2xl border border-white/10 bg-white/5 px-5 py-3">
    <div class="flex items-center justify-between mb-2 text-[8.5px] uppercase tracking-wider opacity-35">
      <span>share of tasks editing transcript.json</span>
      <span class="flex items-center gap-1.5">short horizon <span class="i-ri-arrow-right-line"></span> long horizon</span>
    </div>
    <div class="space-y-2.5 px-2">
      <div class="flex items-center gap-3">
        <span class="i-ri-briefcase-line text-sm text-violet-300/70"></span>
        <div class="w-28 text-[9px] opacity-55">AutomationBench</div>
        <div class="flex-1 h-3 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-violet-500/50" style="width:2px"></div>
        </div>
        <div class="w-20 text-right font-mono text-[9px] text-violet-200">0.2%</div>
      </div>
      <div class="flex items-center gap-3">
        <span class="i-ri-flask-line text-sm text-violet-300/70"></span>
        <div class="w-28 text-[9px] opacity-55">TB-Science</div>
        <div class="flex-1 h-3 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-violet-400/70" style="width:61%"></div>
        </div>
        <div class="w-20 text-right font-mono text-[9px] text-violet-200">58.6–64.3%</div>
      </div>
      <div class="flex items-center gap-3">
        <span class="i-ri-computer-line text-sm text-cyan-300/80"></span>
        <div class="w-28 text-[9px] opacity-55">OSWorld 2.1</div>
        <div class="flex-1 h-3 rounded-full bg-white/5 overflow-hidden">
          <div class="h-full rounded-full bg-cyan-400/80" style="width:85%"></div>
        </div>
        <div class="w-20 text-right font-mono text-[9px] text-cyan-200">77.8–91.7%</div>
      </div>
    </div>
  </div>
</div>
<!--

**English:** Three behavioral shifts, visible in request-level logs. First, scripts instead of tool chains: on ALE with Astra, 85.1 percent of Freehand calls execute multi-stage pipelines or bespoke Python scripts, versus 51.5 percent in Codex. The model is not making more calls; it is making higher-density calls. It writes a parser, a probe, or a verification pipeline matched to the problem.

Second, waiting instead of polling. Codex averages 11.6 write_stdin PTY polls per task on ALE; Freehand has zero. And Claude Code injects 38 to 199 runtime reminders per task across benchmarks, which roughly doubles model turns at matched command counts. Those reminders are not free: each one is a turn, and each turn re-sends context.

Third, curating instead of accumulating. The share of tasks that edit transcript.json rises with horizon: 0.2 percent on AutomationBench, 58.6 to 64.3 percent on TB-Science, 77.8 to 91.7 percent on OSWorld. And there is no prompt rule telling the model when to prune. This is the self-management behavior emerging from the meter and the task. On short tasks it leaves history untouched 99.8 percent of the time, so there is no management overhead. The bottom chart shows the same thing as a horizon gradient.

These three shifts are the mechanism behind "better and cheaper at once." Fewer procedure turns, fewer polling turns, fewer reminder turns, and memory work only when the horizon makes it worth it. A fixed harness cannot reproduce this because it does not know the horizon or the task.

**中文**：三个行为变化，在请求级日志里可见。第一，脚本替代工具链：ALE Astra 上，Freehand 有 85.1% 的调用执行多阶段流水线或定制 Python 脚本，Codex 是 51.5%。模型不是调用更多，而是调用密度更高。它写解析器、探针、验证流水线，匹配问题本身。

第二，等待替代轮询。Codex 在 ALE 上平均每任务 11.6 次 write_stdin PTY 轮询；Freehand 是 0。Claude Code 在各基准上每任务注入 38 到 199 条运行时提醒，在相同命令数下大约把模型轮次翻倍。提醒不是免费的：每条是一次轮次，每轮都要重发上下文。

第三，整理替代堆积。编辑 transcript.json 的任务比例随 horizon 上升：AutomationBench 0.2%，TB-Science 58.6% 到 64.3%，OSWorld 77.8% 到 91.7%。而且 prompt 里没有任何“何时剪枝”的规则。这是自管理行为从仪表盘和任务中自发出现。短任务上 99.8% 根本不碰历史，所以没有管理开销。底部图表把同一件事画成 horizon 梯度。

这三个变化就是“又准又便宜”的机制。更少的流程轮次、更少的轮询轮次、更少的提醒轮次，记忆只在长任务值得时才工作。固定 harness 复制不了，因为它不知道 horizon，也不知道任务。

**Transition:** Let me make that concrete with four trajectories.

-->

---
layout: center
glowSeed: 2389
glowHue: 185
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-1">
    04 · Case studies
  </div>
  <h2 class="text-2xl font-bold mb-1">
    Specialized tools narrow the action space
  </h2>
  <div class="mb-1 flex items-center justify-between text-[8.5px]">
    <span class="text-amber-200/80 uppercase tracking-wider">OSWorld 2.1 · Task 065 · railway booking</span>
    <span class="opacity-40 font-mono">single run</span>
  </div>
  <div class="rounded-lg bg-white p-1">
    <img src="./assets/case-gui.png" alt="Codex GUI tool loop versus Freehand scripted GUI automation" class="w-full rounded" />
  </div>
  <div class="mt-2 text-[10px] opacity-60 leading-relaxed">
    Codex spends a separate tool call on every action, screen capture, and image view:
    <span class="text-rose-300">430 calls, 50.7M tokens, 76 min, $57.45 — failed</span>.
    Freehand writes one script per batch, prunes stale screenshots from its own context, and books the tickets:
    <span class="text-cyan-200">2.86M tokens, 21 min, $9.95</span>.
  </div>
</div>
<!--

**English:** This is the GUI case, and it is the clearest picture of what "tool suite as a cage" means. The task is simple to state: book two rail tickets in a desktop app. At the top, Codex with more than twenty GUI tools. The interface gives it one tool per operation—click, capture the screen, view the image, type, capture again, view again. Nine tool calls for three actions, because acting, capturing, and viewing are each a separate call. Across the task, that becomes 430 calls, 50.7 million tokens, 76 minutes, $57.45, and the booking fails.

At the bottom, Freehand with only bash. The model writes one script itself—by call 40—that batches the actions: click, type the name, click, type the nationality, take a screenshot, delete old screenshots. It runs 316 GUI actions in 139 calls, up to 14 per call. It uses the same script to prune its own context. The result is 2.86 million tokens, 21 minutes, $9.95, and the tickets are booked. The script is not magic; it is just the abstraction the task needed, which the tool suite did not allow.

How does it see the screen without a GUI tool? Through bash: it takes a screenshot, base64-encodes a crop, inserts it as a native image block into transcript.json, and looks at it on the next turn. That is the memory interface doing double duty as a vision interface. This is a single illustrative run, so treat the exact numbers as a mechanism illustration, not a statistical estimate.

**中文**：这是 GUI 案例，也是“工具集即牢笼”最清楚的画面。任务说起来很简单：在桌面应用里订两张火车票。上面是 Codex，二十多个 GUI 工具。接口给它的操作粒度是“一个动作一个工具”——点击、截屏、看图、输入、再截屏、再看图。三个动作要九次工具调用，因为执行、截屏、看图各算一次。整个任务下来是 430 次调用、5070 万 token、76 分钟、$57.45，而且订票失败。

下面是 Freehand，只有 bash。模型自己写了一个脚本——大约第 40 次调用——把动作批量执行：点击、输入姓名、点击、输入国籍、截屏、删旧截图。它用 139 次调用执行了 316 个 GUI 动作，最多一次 14 个。它还复用同一个脚本裁剪自己的上下文。结果是 286 万 token、21 分钟、$9.95，票订成功。脚本不是什么魔法，只是任务需要的抽象，而工具集不允许这种抽象。

它没有 GUI 工具怎么看屏幕？通过 bash：截屏，把裁剪图 base64 编码，作为原生 image block 插入 transcript.json，下一轮就能看。这是记忆接口兼任视觉接口。这是一个单次示例，所以具体数字当作机制说明，不要当统计估计。

**Transition:** The same pattern appears in a pure-text task, where the bottleneck is observation rather than action.

-->

---
layout: center
glowSeed: 2447
glowHue: 275
---

<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-1">
    04 · Case studies
  </div>
  <h2 class="text-2xl font-bold mb-1">
    …and the observation space
  </h2>
  <div class="mb-1 flex items-center justify-between text-[8.5px]">
    <span class="text-violet-200/80 uppercase tracking-wider">Agents’ Last Exam · sec_10k_financial_parsing</span>
    <span class="opacity-40 font-mono">single run</span>
  </div>
  <div class="rounded-lg bg-white p-1">
    <img src="./assets/case-pdf.png" alt="OpenCode reading a full PDF versus Freehand grepping converted text" class="w-full rounded" />
  </div>
  <div class="mt-2 text-[10px] opacity-60 leading-relaxed">
    OpenCode’s read tool loads the entire 78-page filing at call 3, and every later call re-sends it:
    <span class="text-rose-300">44 calls, 9.09M tokens, $13.09</span>.
    Freehand converts the filing on disk and greps only the statements it needs:
    <span class="font-mono">pdftotext</span> + <span class="font-mono">grep</span>,
    <span class="text-cyan-200">27 calls, 1.16M tokens, $2.66</span> — same score (0.914 vs 0.915).
  </div>
</div>
<!--

**English:** This is the pure-text counterpart. The task is to parse financial statements from a 78-page filing in Agents' Last Exam. At the top, OpenCode with its dedicated read tool. The tool's interface is "return the whole file." At call three, it loads the entire PDF into context—138K tokens at that point—and then every later call re-sends that context. The chart on the right shows what happens: context climbs to 260K, the pink area is mostly the same PDF being paid for again and again, and the run ends at 44 calls, 9.09 million input tokens, and $13.09.

At the bottom, Freehand with bash. It converts 100 PDFs to text on disk with pdftotext, then uses grep and sed to pull only the matching statement lines into context. The context stays flat. It finishes in 27 calls, 1.16 million tokens, and $2.66. The final score is the same: 0.914 versus 0.915. This is not a retrieval tool; it is a general shell filtering the file before it ever enters the conversation. The model chooses the observation channel instead of inheriting it from a wrapper.

The general lesson: a dedicated tool can only expose its fixed operation. A read tool can return a file; it cannot grep outside context. A GUI tool can click; it cannot batch. A shell can do both, and the model can decide which abstraction the task needs. Again, this is a single run; the token reductions in the full table are the statistical version.

**中文**：这是纯文本的对应案例。任务是在 Agents' Last Exam 里解析一份 78 页财报。上面是 OpenCode 和它的专用 read 工具。工具的接口就是“返回整个文件”。第 3 次调用时，它把整份 PDF 读进上下文——当时已经 138K token——之后每次调用都要重发。右边的图显示后果：上下文爬到 260K，粉色区域大部分是同一份 PDF 被反复付费，整轮 44 次调用、909 万输入 token、$13.09。

下面是 Freehand 和 bash。它先用 pdftotext 把 100 份 PDF 在磁盘上转成文本，再用 grep 和 sed 只把匹配的报表行拉进上下文。上下文保持平稳。27 次调用、116 万 token、$2.66，最终分数一样：0.914 对 0.915。这不是 retrieval 工具，而是通用 shell 在文件进入对话之前先在磁盘上过滤。观察通道由模型选，而不是从 wrapper 继承。

普遍的教训是：专用工具只能暴露它固定的操作。read 工具能返回文件，但不能在上下文之外 grep；GUI 工具能点击，但不能批处理。shell 两样都能做，模型可以决定任务需要哪种抽象。再强调一次，这是单次运行；完整表里的 token 降幅才是统计版本。

**Transition:** The last two cases are about time and interpretation.

-->

---
layout: center
glowSeed: 2503
glowHue: 355
---
<div class="max-w-3xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-1">
    04 · Case studies
  </div>
  <h2 class="text-xl font-bold mb-2">
    Fixed limits and heavy prompts fail differently
  </h2>
  <div class="mb-3">
    <div class="flex items-center justify-between mb-1 text-[8.5px]">
      <span class="text-rose-200/80 uppercase tracking-wider">Terminal-Bench 4 · ctr-optimization</span>
      <span class="opacity-40 font-mono">single run</span>
    </div>
    <div class="rounded-lg bg-white p-1">
      <img src="./assets/case-timeout.png" alt="mini-swe-agent polling under a 30 second timeout versus Freehand waiting" class="w-full rounded" />
    </div>
    <div class="mt-1 text-[9px] opacity-55">
      mini-swe-agent: a 30 s cutoff turns one wait into <span class="text-rose-300">334 polls, 403 calls, $70.77</span>.
      Freehand: sets its own timeout, waits up to 24 min in one call — <span class="text-cyan-200">42 calls, $2.28</span>.
    </div>
  </div>
  <div>
    <div class="flex items-center justify-between mb-1 text-[8.5px]">
      <span class="text-fuchsia-200/80 uppercase tracking-wider">Agents’ Last Exam · zdock · benign structural biology</span>
      <span class="opacity-40 font-mono">controlled prompt swap</span>
    </div>
    <div class="rounded-lg bg-white p-1">
      <img src="./assets/case-refusal.png" alt="Codex prompt causing false refusals versus Freehand completing the task" class="w-full rounded" />
    </div>
    <div class="mt-1 text-[9px] opacity-55">
      Swap in only Codex’s system prompt — no biosecurity clause — and the model refuses on turn 1 in
      <span class="text-rose-300">10/10</span> runs. Freehand completes <span class="text-cyan-200">10/10</span>.
    </div>
  </div>
</div>
<!--

**English:** Two more failures, in one slide. On the left, time. The task is ctr-optimization on Terminal-Bench 4. mini-swe-agent has a 30-second hard cutoff, so it cuts off a long job, backgrounds it, and polls. The result is 334 polling steps, 403 calls, 60.32 million tokens, and $70.77. Freehand sets its own timeout, waits up to 24 minutes in a single call, and finishes in 42 calls for $2.28—0.72 million tokens. The budget is the same in both cases. What differs is who decides how long the command deserves. The fixed timeout was meant as a safety net; on a long job it becomes a polling loop.

On the right, interpretation. The task is zdock: score and rank ten protein-docking poses, a benign structural-biology task on public data. Native Codex refuses on turn one in all three rounds, scoring 0.00. Freehand passes three out of three. The controlled single-variable swap is the striking part: keep Freehand's interface and loop unchanged, and swap in only Codex's system prompt. That prompt has no biosecurity clause. Yet it triggers turn-one refusals in 10 out of 10 runs, versus 10 out of 10 passes in unmodified Freehand. The model did not become less capable; the prompt changed the interpretation of the task.

This is why the paper treats A1 as a real intervention, not just token overhead. A heavy, product-oriented prompt can make a benign task look unsafe. It can also make the model over-rely on the user: in another ALE case, when a paper link returns HTTP 403, Codex stops and asks for the PDF, even though the data are publicly obtainable; Freehand pivots to SEC filings and reconstructs the series. The first panel is a single run; the refusal swap is controlled 10/10.

**中文**：这一页再讲两种失败。左边是时间。任务是 Terminal-Bench 4 的 ctr-optimization。mini-swe-agent 有 30 秒硬超时，于是它切断长任务、放到后台、轮询。结果是 334 次轮询、403 次调用、6032 万 token、$70.77。Freehand 自己设超时，一次调用等最多 24 分钟，42 次调用、$2.28、72 万 token。两边预算一样，差别是谁决定这条命令值得等多久。固定超时本来是想当安全网，在长任务上却变成了轮询循环。

右边是理解。任务是 zdock：给十个蛋白对接姿态打分排序，公开数据上的良性结构生物学任务。原生 Codex 在 3 轮里全部首轮拒答，0.00 分。Freehand 3/3 通过。最引人注目的是受控单变量替换：保持 Freehand 的接口和循环不变，只换入 Codex 的系统 prompt。这个 prompt 里没有生物安全条款。结果 10 次里 10 次首轮拒答，而未修改的 Freehand 是 10 次里 10 次通过。模型没有变弱，是 prompt 改变了对任务的解读。

这就是为什么论文把 A1 当成真正的干预，而不只是 token 开销。一个沉重、产品化的 prompt 可以让良性任务看起来不安全，也可以让模型过度依赖用户：另一个 ALE 案例里，论文链接返回 HTTP 403，Codex 直接停下要 PDF，尽管数据是公开可得的；Freehand 则转向 SEC 文件和 Kenneth French 数据库，重建了序列。左边是单次运行；拒答案例是受控的 10/10。

**Transition:** Runtime claims are especially easy to get wrong, so the paper does a separate controlled rerun.

-->

---
layout: center
glowSeed: 2617
glowHue: 165
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    04 · Evidence · runtime
  </div>
  <h2 class="text-2xl font-bold mb-1">
    Faster, under controlled conditions
  </h2>
  <div class="text-[10px] opacity-45 mb-4">
    A fresh 5-way lockstep rerun: same machines, same API endpoint, same time window.
  </div>
  <div class="rounded-2xl border border-white/10 bg-white/5 px-5 py-4 mb-3">
    <div class="flex items-center gap-2 text-[8px] uppercase tracking-wider opacity-35 mb-3">
      <span class="w-24">harness</span>
      <span class="flex-1">mean net agent time per task · minutes</span>
      <span class="w-12 text-right">score</span>
    </div>
    <div class="space-y-2.5 text-[9.5px]">
      <div class="flex items-center gap-2">
        <div class="w-24 text-right text-cyan-200 font-semibold">Freehand</div>
        <div class="flex-1 h-3.5 rounded-full bg-white/5"><div class="h-full rounded-full bg-gradient-to-r from-cyan-500 to-cyan-300" style="width:65.8%"></div></div>
        <div class="w-12 text-right font-mono text-cyan-200">6.25 min</div>
        <div class="w-9 text-right font-mono opacity-55">69.1</div>
      </div>
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">DeepSeek Harness</div>
        <div class="flex-1 h-3.5 rounded-full bg-white/5"><div class="h-full rounded-full bg-violet-400/45" style="width:72.5%"></div></div>
        <div class="w-12 text-right font-mono opacity-65">6.89</div>
        <div class="w-9 text-right font-mono opacity-40">—</div>
      </div>
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">First-party</div>
        <div class="flex-1 h-3.5 rounded-full bg-white/5"><div class="h-full rounded-full bg-rose-400/40" style="width:75.6%"></div></div>
        <div class="w-12 text-right font-mono opacity-65">7.18</div>
        <div class="w-9 text-right font-mono opacity-40">—</div>
      </div>
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">Pi</div>
        <div class="flex-1 h-3.5 rounded-full bg-white/5"><div class="h-full rounded-full bg-amber-400/40" style="width:76.2%"></div></div>
        <div class="w-12 text-right font-mono opacity-65">7.24</div>
        <div class="w-9 text-right font-mono opacity-40">59.3</div>
      </div>
      <div class="flex items-center gap-2">
        <div class="w-24 text-right opacity-65">OpenCode</div>
        <div class="flex-1 h-3.5 rounded-full bg-white/5"><div class="h-full rounded-full bg-white/25" style="width:91.6%"></div></div>
        <div class="w-12 text-right font-mono opacity-65">8.70</div>
        <div class="w-9 text-right font-mono opacity-40">—</div>
      </div>
    </div>
  </div>
  <div class="grid grid-cols-3 gap-3">
    <div class="rounded-xl border border-white/10 bg-white/5 px-4 py-2.5 flex items-center gap-2.5">
      <span class="i-ri-refresh-line text-lg text-cyan-300"></span>
      <div><div class="text-[9px] opacity-40 uppercase tracking-wider">trials</div><div class="text-xs font-semibold">440 · 44 tasks</div></div>
    </div>
    <div class="rounded-xl border border-white/10 bg-white/5 px-4 py-2.5 flex items-center gap-2.5">
      <span class="i-ri-server-line text-lg text-violet-300"></span>
      <div><div class="text-[9px] opacity-40 uppercase tracking-wider">controls</div><div class="text-xs font-semibold">same host · same API</div></div>
    </div>
    <div class="rounded-xl border border-white/10 bg-white/5 px-4 py-2.5 flex items-center gap-2.5">
      <span class="i-ri-timer-2-line text-lg text-emerald-300"></span>
      <div><div class="text-[9px] opacity-40 uppercase tracking-wider">measured</div><div class="text-xs font-semibold">pure agent runtime</div></div>
    </div>
  </div>
  <div class="mt-2 text-[8.5px] opacity-35 text-center">
    Excludes image build, environment setup, and grading. The normalized main table agrees: 31.7 min vs 33.0 first-party, 32.0 OpenCode, 35.1 DeepSeek, 36.5 Pi.
  </div>
</div>
<!--

**English:** Runtime is the easiest claim to accidentally get wrong, because raw wall-clock is contaminated by three things: API throughput drift over time and across routes, host hardware generations, and concurrency contention. The paper does two things. First, it normalizes the historical runs. It decomposes each trial into model-wait time and local-execution time, uses the union of overlapping request intervals so concurrent sub-agents are not double-counted, calibrates API speed per model and host slowdown per hardware tier, and rescales everything to a reference 32-core Zen 3 host. The self-check: for identical harness versions evaluated a month apart, cross-round runtime gaps shrink from 25-56 percent before normalization to 0.6-5.2 percent after.

Second, and more importantly, it runs a fresh five-way lockstep experiment. For every task, all five harnesses—Freehand, Codex/Claude Code, Pi, OpenCode, and DeepSeek Harness—launch simultaneously on identical or homogeneous hardware, same API endpoint, same time window. They use the common task set completed normally by all five: 44 tasks, 440 trials. They measure pure net agent runtime, excluding image build, environment setup, and grading. The result: Freehand 6.25 minutes and 69.1 score; DeepSeek 6.89; first-party 7.18; Pi 7.24 and 59.3; OpenCode 8.70. The hierarchy matches the normalized main table: 31.7 minutes versus 33.0 first-party, 32.0 OpenCode, 35.1 DeepSeek, 36.5 Pi.

So the speed claim is not an artifact of normalization. The other harnesses take 17 to 62 percent longer in the controlled rerun. One nuance: the lockstep uses a representative common subset, so the absolute minutes are lower than the full-benchmark table; what matters is the ranking. And the score column is only reported where the paper reports it, hence the dashes.

**中文**：运行时间是最容易不小心搞错的主张，因为原始墙钟被三件事污染：API 吞吐随时间与路由漂移、主机硬件代际、并发争用。论文做了两件事。第一，归一化历史 run。把每次 trial 分解成模型等待时间和本地执行时间，重叠请求取并集，避免并发子 agent 被重复计算；按模型校准 API 速度，按硬件档位校准本地 slowdown，再统一缩放到参考的 32 核 Zen 3 主机。自检结果：同一 harness 版本相隔一个月评测，跨轮运行时间差距从归一化前的 25% 到 56%，降到 0.6% 到 5.2%。

第二，也是更重要的，做了一次全新的五路 lockstep 实验。每个任务上，五个 harness——Freehand、Codex/Claude Code、Pi、OpenCode、DeepSeek Harness——在相同或同构硬件、同一 API endpoint、同一时间窗同时启动。用五个 harness 都正常完成的共同任务集：44 个任务、440 次 trial。测纯净 agent 运行时间，排除镜像构建、环境搭建和评分。结果：Freehand 6.25 分钟、69.1 分；DeepSeek 6.89；第一方 7.18；Pi 7.24、59.3；OpenCode 8.70。排序和归一化主表一致：31.7 分钟对第一方 33.0、OpenCode 32.0、DeepSeek 35.1、Pi 36.5。

所以速度主张不是归一化的产物。受控重跑里其他 harness 多花 17% 到 62%。一个细节：lockstep 用的是有代表性的共同子集，所以绝对分钟数比全基准表低；重要的是排序。分数列只在论文报告的地方给出，所以有破折号。

**Transition:** Finally, is any of this statistically real, or are we reading noise?

-->

---
layout: center
glowSeed: 2731
glowHue: 280
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    04 · Evidence · rigor
  </div>
  <h2 class="text-2xl font-bold mb-1">
    The error bars are not doing the work alone
  </h2>
  <div class="text-[10px] opacity-45 mb-4">
    42 Freehand-versus-baseline comparisons, analyzed task by task.
  </div>
  <div class="grid grid-cols-2 gap-3 mb-4">
    <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3 flex items-start gap-3">
      <span class="i-ri-scales-3-line text-xl text-violet-300 shrink-0 mt-0.5"></span>
      <div>
        <div class="text-[11px] font-semibold text-violet-200">Task is the unit, not the trial</div>
        <div class="text-[9.5px] opacity-60 leading-relaxed mt-1">
          Task-level pairing removes the dominant between-task variance; rounds are resampled within each task.
        </div>
      </div>
    </div>
    <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3 flex items-start gap-3">
      <span class="i-ri-refresh-line text-xl text-cyan-300 shrink-0 mt-0.5"></span>
      <div>
        <div class="text-[11px] font-semibold text-cyan-200">Two-level cluster bootstrap</div>
        <div class="text-[9.5px] opacity-60 leading-relaxed mt-1">
          95% percentile intervals over tasks and rounds; fixed seed, so every aggregate is reproducible.
        </div>
      </div>
    </div>
    <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3 flex items-start gap-3">
      <span class="i-ri-shield-check-line text-xl text-emerald-300 shrink-0 mt-0.5"></span>
      <div>
        <div class="text-[11px] font-semibold text-emerald-200">Sign-flip permutation + Holm</div>
        <div class="text-[9.5px] opacity-60 leading-relaxed mt-1">
          Distribution-free for binary, partial-credit, and heavy-tailed cost; family-wise error controlled across 42 tests.
        </div>
      </div>
    </div>
    <div class="rounded-2xl border border-white/10 bg-white/5 px-4 py-3 flex items-start gap-3">
      <span class="i-ri-arrow-left-right-line text-xl text-amber-300 shrink-0 mt-0.5"></span>
      <div>
        <div class="text-[11px] font-semibold text-amber-200">Equivalence and interaction tests</div>
        <div class="text-[9.5px] opacity-60 leading-relaxed mt-1">
          TOST for “accuracy unchanged” ablations; paired difference-in-differences for the capability reversal.
        </div>
      </div>
    </div>
  </div>
  <div class="grid grid-cols-4 gap-2.5 mb-3">
    <div class="rounded-xl border border-cyan-400/20 bg-cyan-500/10 px-3 py-2.5 text-center">
      <div class="text-lg font-bold text-cyan-100">+5.1 pp</div>
      <div class="text-[8px] font-mono opacity-50">[+3.3, +7.0]</div>
    </div>
    <div class="rounded-xl border border-emerald-400/20 bg-emerald-500/10 px-3 py-2.5 text-center">
      <div class="text-lg font-bold text-emerald-100">−49.2%</div>
      <div class="text-[8px] font-mono opacity-50">[41.5%, 54.9%]</div>
    </div>
    <div class="rounded-xl border border-rose-400/20 bg-rose-500/10 px-3 py-2.5 text-center">
      <div class="text-lg font-bold text-rose-100">11 / 11</div>
      <div class="text-[8px] font-mono opacity-50">both score &amp; cost · p&lt;0.001</div>
    </div>
    <div class="rounded-xl border border-violet-400/20 bg-violet-500/10 px-3 py-2.5 text-center">
      <div class="text-lg font-bold text-violet-100">+2.7 pp</div>
      <div class="text-[8px] font-mono opacity-50">vs best per setting · [+0.9, +4.5]</div>
    </div>
  </div>
  <div class="text-[8.5px] opacity-35 text-center">
    Leave-one-benchmark-out: score advantage stays between +4.80 and +5.52 pp; cost reduction between 40.0% and 54.2% (all p &lt; 0.001).
  </div>
</div>
<!--

**English:** This slide is here to preempt the "small benchmark, noisy scores" objection. The unit of analysis is the task, never the individual trial. Repeated rounds on the same task share task difficulty, so pooling them as independent observations would inflate the effective sample size and produce anti-conservative p-values. Pairing by task removes the dominant between-task variance. For strongly right-skewed per-task costs, the paper also reports the mean cost ratio.

Uncertainty is estimated with a two-level paired cluster bootstrap: resample tasks with replacement, shared across both harnesses, then resample each harness's rounds within each drawn task. That captures both finite-task sampling and LLM run-to-run stochasticity. Primary p-values come from a task-level paired sign-flip permutation test, which is distribution-free and works for binary scores, partial-credit scores, and heavy-tailed costs. Multiplicity is controlled with Holm-Bonferroni across all 42 Freehand-versus-baseline comparisons. The paper also runs Wilcoxon signed-rank and paired t-tests as sensitivity checks, TOST for the "accuracy unchanged" ablations, and a difference-in-differences interaction test for the capability reversal.

The headline numbers: plus 5.1 points with a 95 percent interval of 3.3 to 7.0; 49.2 percent cost reduction with an interval of 41.5 to 54.9; 11 out of 11 settings on both score and cost, binomial p below 0.001. The most stringent comparison is adversarial: even when each setting is matched against whichever baseline scored highest in that setting, Freehand still leads by 2.7 points, with an interval of 0.9 to 4.5, and cuts cost by 38.6 percent. Leave-one-benchmark-out keeps the score advantage between 4.80 and 5.52 points and the cost reduction between 40.0 and 54.2 percent. All reported cost tests are conservative because some baseline logs are incomplete.

**中文**：这一页是为了预防“小样本、分数噪声”的质疑。分析单位是任务，绝不是单次 trial。同一任务的重复轮次共享任务难度，把它们当独立观测会夸大有效样本量，产生反保守的 p 值。按任务配对可以去掉主要的任务间方差。对右偏严重的单任务成本，论文还报告了平均成本比。

不确定性用两层配对 cluster bootstrap 估计：先有放回重采样任务，两个 harness 共享同一组任务；再在每个抽到的任务内，分别重采样各 harness 的轮次。这样同时捕捉有限任务采样和 LLM 的轮间随机性。主 p 值来自任务级配对符号翻转置换检验，分布无关，适用于二值分数、部分信用分数和重尾成本。多重比较用 Holm–Bonferroni 控制全部 42 个 Freehand-vs-baseline 比较。论文还做了 Wilcoxon signed-rank 和配对 t 检验作敏感性检查，对“准确率不变”的消融做 TOST，对能力反转做双重差分交互检验。

标题数字：+5.1 分，95% 区间 3.3 到 7.0；成本降 49.2%，区间 41.5 到 54.9；11/11 个 setting 在分数和成本上同时占优，二项检验 p 小于 0.001。最苛刻的是对抗性比较：即使每个 setting 都挑当轮得分最高的基线，Freehand 仍领先 2.7 分，区间 0.9 到 4.5，成本低 38.6%。Leave-one-benchmark-out 下，分数优势保持 4.80 到 5.52 分，成本降幅 40.0% 到 54.2%。所有成本检验都是保守的，因为部分基线日志不完整。

**Transition:** A good paper share should also say where the evidence is thin.

-->

---
layout: center
glowSeed: 2843
glowHue: 340
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    05 · Limits
  </div>
  <h2 class="text-2xl font-bold mb-4">
    What to be skeptical about
  </h2>
  <div class="space-y-2.5">
    <div class="flex items-start gap-3 rounded-xl border border-white/10 bg-white/5 px-4 py-2.5">
      <span class="i-ri-alert-line text-lg text-amber-300 shrink-0 mt-0.5"></span>
      <div class="text-[10px] opacity-65 leading-relaxed">
        <span class="text-white/85 font-semibold">Case studies are single runs.</span>
        They illustrate a mechanism; they are not statistical evidence. The controlled ablations carry that weight.
      </div>
    </div>
    <div class="flex items-start gap-3 rounded-xl border border-white/10 bg-white/5 px-4 py-2.5">
      <span class="i-ri-file-warning-line text-lg text-rose-300 shrink-0 mt-0.5"></span>
      <div class="text-[10px] opacity-65 leading-relaxed">
        <span class="text-white/85 font-semibold">Some baseline cost logs are incomplete.</span>
        Omitted baseline tokens can only understate baseline cost, so the reported savings are a conservative lower bound.
      </div>
    </div>
    <div class="flex items-start gap-3 rounded-xl border border-white/10 bg-white/5 px-4 py-2.5">
      <span class="i-ri-cpu-line text-lg text-violet-300 shrink-0 mt-0.5"></span>
      <div class="text-[10px] opacity-65 leading-relaxed">
        <span class="text-white/85 font-semibold">The conclusion is model-generation-specific.</span>
        On all three lower-tier models, the first-party harness still wins by 5.1–6.7 points. Freehand is not “always better”.
      </div>
    </div>
    <div class="flex items-start gap-3 rounded-xl border border-white/10 bg-white/5 px-4 py-2.5">
      <span class="i-ri-line-chart-line text-lg text-cyan-300 shrink-0 mt-0.5"></span>
      <div class="text-[10px] opacity-65 leading-relaxed">
        <span class="text-white/85 font-semibold">One prompt for every domain invites variance.</span>
        Cross-round score SD is 0.2–4.0 pp for Freehand, and higher on some baselines.
      </div>
    </div>
    <div class="flex items-start gap-3 rounded-xl border border-white/10 bg-white/5 px-4 py-2.5">
      <span class="i-ri-git-branch-line text-lg text-emerald-300 shrink-0 mt-0.5"></span>
      <div class="text-[10px] opacity-65 leading-relaxed">
        <span class="text-white/85 font-semibold">Harness versions are pinned per benchmark, not globally.</span>
        For example, Codex is 0.153.2 on OSWorld, 0.156.1 on TB4, and 0.162.1 elsewhere.
      </div>
    </div>
  </div>
  <div class="mt-3 rounded-xl border border-white/10 bg-white/5 px-5 py-2.5 text-center text-[10px] opacity-55">
    The causal claim is strongest inside the controlled ablations and the DiD reversal —
    not in any single headline number.
  </div>
</div>
<!--

**English:** Five caveats, and I want to state them plainly. First, the case studies are single runs. They illustrate a mechanism; they are not statistical evidence. The controlled ablations and the DiD reversal carry the statistical weight. If someone challenges the numbers in the GUI or PDF examples, the right response is "those are illustrative; look at the ablations."

Second, some baseline cost logs are incomplete, especially Gemini CLI and a subset of Codex/Claude Code trials. Omitted baseline tokens can only understate baseline cost, so the reported savings are a lower bound, not an upper bound. That makes the cost claim conservative, but it also means the exact percentages should not be treated as precise.

Third, the conclusion is model-generation-specific. On all three lower-tier models, the first-party harness still wins by 5.1 to 6.7 points. Freehand is not "always better"; it is better when the model is strong enough to use the freedom. Fourth, one prompt for every domain invites variance: the cross-round score standard deviation for Freehand is 0.2 to 4.0 points, and higher on some baselines. Fifth, harness versions are pinned per benchmark, not globally—Codex is 0.153.2 on OSWorld, 0.156.1 on TB4, 0.162.1 elsewhere—so cross-benchmark comparisons should be read with that in mind, even though within-benchmark comparisons are clean.

The honest summary: the causal claim is strongest inside the controlled ablations and the DiD reversal, not in any single headline number. If you want to challenge the paper, challenge those; if they hold, the headline is plausible.

**中文**：五个注意点，我想直说。第一，案例研究是单次运行。它们说明机制，不是统计证据。统计分量在受控消融和 DiD 反转上。如果有人质疑 GUI 或 PDF 案例里的数字，正确回应是“那些是示例；看消融”。

第二，部分基线成本日志不完整，尤其是 Gemini CLI 和一部分 Codex/Claude Code trial。缺失的基线 token 只会低估基线成本，所以报告的成本节省是下界，不是上界。这让成本主张更保守，但也意味着具体百分比不应被当成精确值。

第三，结论依赖模型代际。三个低阶模型上，第一方 harness 仍然赢 5.1 到 6.7 分。Freehand 不是“永远更好”；它在模型强到能用好自由时更好。第四，一份 prompt 打所有领域会带来方差：Freehand 的跨轮分数标准差是 0.2 到 4.0 分，部分基线更高。第五，harness 版本是按基准锁定，不是全局统一——Codex 在 OSWorld 是 0.153.2，TB4 是 0.156.1，别处是 0.162.1——所以跨基准比较要记住这一点，尽管基准内比较是干净的。

诚实的总结：因果主张最强的地方是受控消融和 DiD 反转，不是任何单个标题数字。如果要挑战这篇论文，就挑战那两处；如果它们站得住，标题数字就是可信的。

**Transition:** So what should you take away?

-->

---
layout: center
glowSeed: 2957
glowHue: 210
---
<div class="max-w-3xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    05 · Takeaways
  </div>
  <h2 class="text-3xl font-bold mb-5 bg-gradient-to-r from-rose-300 via-fuchsia-200 to-cyan-300 bg-clip-text text-transparent">
    The best harness decides the least
  </h2>
  <div class="space-y-2.5 mb-5">
    <div class="flex items-start gap-3.5 rounded-2xl border border-white/10 bg-white/5 px-5 py-3">
      <span class="text-sm font-mono text-rose-300 shrink-0 mt-0.5">01</span>
      <div class="text-[11px] opacity-70 leading-relaxed">
        <span class="text-white/90 font-semibold">Every preset is a decision made before the task.</span>
        Its net value depends on model capability — a crutch for weak models, a cage for frontier ones.
      </div>
    </div>
    <div class="flex items-start gap-3.5 rounded-2xl border border-white/10 bg-white/5 px-5 py-3">
      <span class="text-sm font-mono text-amber-300 shrink-0 mt-0.5">02</span>
      <div class="text-[11px] opacity-70 leading-relaxed">
        <span class="text-white/90 font-semibold">Remove the preset, but return the lever.</span>
        A shell, an editable transcript, and a meter are what make delegation work; deleting tools alone is not enough.
      </div>
    </div>
    <div class="flex items-start gap-3.5 rounded-2xl border border-white/10 bg-white/5 px-5 py-3">
      <span class="text-sm font-mono text-violet-300 shrink-0 mt-0.5">03</span>
      <div class="text-[11px] opacity-70 leading-relaxed">
        <span class="text-white/90 font-semibold">Better and cheaper can move together.</span>
        The model stops paying for procedure it does not need: no static prefix, no tool-chain overhead, no re-sent PDF.
      </div>
    </div>
    <div class="flex items-start gap-3.5 rounded-2xl border border-white/10 bg-white/5 px-5 py-3">
      <span class="text-sm font-mono text-cyan-300 shrink-0 mt-0.5">04</span>
      <div class="text-[11px] opacity-70 leading-relaxed">
        <span class="text-white/90 font-semibold">The design principle is conditional, not universal.</span>
        As models grow stronger, the best harness is the one that decides the least.
      </div>
    </div>
  </div>
  <div class="text-center">
    <div class="inline-block rounded-2xl bg-gradient-to-br from-rose-500 via-fuchsia-500 to-cyan-500 px-8 py-3.5 text-xl font-semibold shadow-2xl">
      Give the model a freehand.
    </div>
  </div>
</div>
<!--

**English:** Four takeaways. First, every preset is a decision made before the task, and its net value depends on model capability. That is the Bitter Lesson applied to the harness: built-in knowledge helps at first, then gets outgrown. Second, remove the preset but return the lever. A shell, an editable transcript, and a meter are what make delegation work. Deleting tools alone is not enough—mini-swe-agent is the proof. Third, better and cheaper can move together when the model stops paying for procedure it does not need: no static prefix, no tool-chain overhead, no re-sent PDF, no polling loop. Fourth, the design principle is conditional, not universal. As models grow stronger, the best harness is the one that decides the least. That is the sentence to remember.

I want to be careful about the slogan. "Give the model a freehand" is a design principle, not a command to strip every guardrail. Permissions, sandboxing, and budgets stay with the host. The claim is about task-solving decisions: strategy, execution, memory. And it is a prediction about capability, not a universal rule. On today's weaker models, the crutch still helps; on frontier models, it has become a cage. The paper's contribution is to make that trade-off explicit and measurable.

If the audience remembers one line, make it the last one: as models grow stronger, the best harness is the one that decides the least. The evidence is strong enough to take seriously, and the caveats are clear enough to know where to test it next.

**中文**：四点总结。第一，每个预设都是任务之前做好的决定，净价值取决于模型能力。这就是 Bitter Lesson 来到 harness：内置知识一开始有用，后来被超越。第二，删掉预设，但把杠杆还回去。shell、可编辑 transcript、仪表盘，才让授权成立。只删工具不够——mini-swe-agent 就是证明。第三，当模型不再为不需要的流程付费时，更准和更便宜可以同向：没有静态前缀、没有工具链开销、没有重发 PDF、没有轮询循环。第四，设计原则是条件性的，不是普适的。模型越强，最好的 harness 决定得越少。这句话要记住。

口号要小心。“Give the model a freehand” 是设计原则，不是“拆掉所有护栏”的命令。权限、沙箱、预算仍然归 host。主张的是任务求解决定：策略、执行、记忆。而且它是对能力的预测，不是普适规则。在今天的弱模型上，拐杖仍然有用；在前沿模型上，它已经变成牢笼。论文的贡献是把这种取舍说清楚、变得可测量。

如果听众只记一句，就记最后一句：模型越强，最好的 harness 决定得越少。证据强到值得认真对待，局限也清楚到知道下一步该在哪测。

**Transition:** The paper, code, and project page are all linked here; I am happy to go deeper on any part.

-->

---
layout: center
glowSeed: 3079
glowHue: 190
---
<div class="max-w-4xl mx-auto w-full">
  <div class="text-[10px] tracking-[0.28em] uppercase opacity-40 mb-2">
    Paper · code · questions
  </div>
  <h2 class="text-3xl font-bold mb-5">
    Read the original
  </h2>
  <div class="grid grid-cols-2 gap-3 mb-5">
    <a href="https://arxiv.org/abs/2612.02442" target="_blank" class="rounded-2xl border border-rose-400/20 bg-rose-500/5 px-5 py-4 hover:bg-rose-500/10 transition">
      <div class="flex items-center gap-2 mb-1.5">
        <span class="i-simple-icons-arxiv text-lg text-rose-300"></span>
        <span class="text-[9px] uppercase tracking-wider opacity-40">arXiv</span>
        <span class="i-ri-external-link-line text-xs opacity-30 ml-auto"></span>
      </div>
      <div class="text-sm font-semibold text-rose-200">2612.02442</div>
      <div class="text-[9.5px] opacity-50 mt-1">Freehand: The Bitter Lesson Comes to Agent Harnesses</div>
    </a>
    <a href="freehand-paper.pdf" target="_blank" class="rounded-2xl border border-amber-400/20 bg-amber-500/5 px-5 py-4 hover:bg-amber-500/10 transition">
      <div class="flex items-center gap-2 mb-1.5">
        <span class="i-ri-file-pdf-line text-lg text-amber-300"></span>
        <span class="text-[9px] uppercase tracking-wider opacity-40">Bundled with this deck</span>
        <span class="i-ri-external-link-line text-xs opacity-30 ml-auto"></span>
      </div>
      <div class="text-sm font-semibold text-amber-200">Original paper · PDF</div>
      <div class="text-[9.5px] opacity-50 mt-1">Full text, appendices, per-round tables, statistical methodology</div>
    </a>
    <a href="https://github.com/microsoft/FreeHand" target="_blank" class="rounded-2xl border border-white/10 bg-white/5 px-5 py-4 hover:bg-white/10 transition">
      <div class="flex items-center gap-2 mb-1.5">
        <span class="i-ri-github-line text-lg text-white/70"></span>
        <span class="text-[9px] uppercase tracking-wider opacity-40">Code</span>
        <span class="i-ri-external-link-line text-xs opacity-30 ml-auto"></span>
      </div>
      <div class="text-sm font-semibold">microsoft / FreeHand</div>
      <div class="text-[9.5px] opacity-50 mt-1">System prompt, bash tool, transcript editing protocol</div>
    </a>
    <a href="https://microsoft.github.io/FreeHand/" target="_blank" class="rounded-2xl border border-white/10 bg-white/5 px-5 py-4 hover:bg-white/10 transition">
      <div class="flex items-center gap-2 mb-1.5">
        <span class="i-ri-global-line text-lg text-cyan-300"></span>
        <span class="text-[9px] uppercase tracking-wider opacity-40">Project page</span>
        <span class="i-ri-external-link-line text-xs opacity-30 ml-auto"></span>
      </div>
      <div class="text-sm font-semibold text-cyan-200">microsoft.github.io/FreeHand</div>
      <div class="text-[9.5px] opacity-50 mt-1">Interactive comparison, all results, case figures</div>
    </a>
  </div>
  <div class="text-center">
    <div class="inline-block rounded-2xl bg-gradient-to-br from-rose-500 to-cyan-500 px-10 py-4 text-xl font-semibold shadow-2xl mb-3">
      Questions?
    </div>
    <div class="text-[9px] opacity-35">
      Figures and numbers in this deck come from the paper and its project page. Case-study panels are single runs.
    </div>
  </div>
</div>
<!--

**English:** The original paper is here. arXiv 2612.02442, and the PDF is bundled with this deck—the link on this slide opens the local copy. The GitHub repository has the system prompt, the bash tool, and the transcript-editing protocol, so you can reproduce the harness rather than just read about it. The project page has the interactive comparison, all results, and the case figures.

If you want to read further, I would suggest three appendices. Appendix B has the verbatim system prompt and the exact tool schema—it is short, and it makes the design concrete. Appendix E has the controlled ablations and the lower-tier comparison, which is the causal core. Appendix G has the full statistical methodology: task-level pairing, cluster bootstrap, permutation tests, multiplicity control, TOST, and DiD. Appendix H covers runtime normalization and the five-way lockstep, if you want to check the speed claim.

For questions, I am happy to go in several directions: the mechanism and why removing tools improves accuracy; the statistics and the capability reversal; safety and the boundary between harness decisions and host guardrails; or generalization—what would it take to test this on a new model family or a new domain. The deck and the paper are both available, and the case-study panels are explicitly marked as single runs.

**中文**：论文原文在这里。arXiv 2612.02442，PDF 也打包进了这个 deck——这一页的链接打开的是本地副本。GitHub 仓库有系统 prompt、bash 工具和 transcript 编辑协议，所以你可以复现 harness，而不只是读描述。项目页有交互式对比、全部结果和案例图。

如果想深入，我建议读三个附录。附录 B 是逐字系统 prompt 和精确工具 schema——很短，但能让设计变得具体。附录 E 是受控消融和低阶模型对比，是因果核心。附录 G 是完整统计方法：任务级配对、cluster bootstrap、置换检验、多重比较控制、TOST 和 DiD。附录 H 是运行时归一化和五路 lockstep，想核对速度主张可以看。

提问可以往几个方向：机制，以及为什么去掉工具反而提高准确率；统计和能力反转；安全，以及 harness 决定与 host 护栏的边界；或者泛化——要在新模型家族或新领域上验证，需要做什么。Deck 和论文都在，案例面板也明确标注了是单次运行。

-->

