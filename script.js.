
"use strict";

/* ============================================================
   TRIAD AI 5.0
   Multi-Agent Event Planning & Decision Intelligence System

   AGENTS:
   1. Mastermind       — Planning and dependency intelligence
   2. Workhorse        — Budget and resource optimisation
   3. Devil's Advocate — Risk and failure analysis
   4. Orchestrator     — Evidence-based final decision

   Architecture: Transparent deterministic agent simulation.
============================================================ */

/* ============================================================
   1. UTILITIES AND SECURITY
============================================================ */

const $ = id => document.getElementById(id);

const escapeHTML = value =>
  String(value ?? "").replace(/[&<>"']/g, char => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#39;"
  }[char]));

const safeNumber = (value, fallback = 0) => {
  const parsed = Number(value);
  return Number.isFinite(parsed) ? parsed : fallback;
};

const money = value =>
  new Intl.NumberFormat("en-IN", {
    style: "currency",
    currency: "INR",
    maximumFractionDigits: 0
  }).format(value);

const clone = value => JSON.parse(JSON.stringify(value));

const assert = (condition, message) => {
  if (!condition) throw new Error(message);
};

const setText = (id, value) => {
  const element = $(id);
  if (element) element.textContent = String(value ?? "");
};

const setHTML = (id, value) => {
  const element = $(id);
  if (element) element.innerHTML = value;
};

const showError = message => {
  alert(message);
};

const clamp = (value, min, max) =>
  Math.min(max, Math.max(min, value));

/* ============================================================
   2. GLOBAL STATE
============================================================ */

let currentPlan = null;
let auditLog = [];
let testResults = [];
let isInitialising = false;

/* ============================================================
   3. AUDIT LOGGING
============================================================ */

function log(agent, event, details = "") {
  const entry = {
    id: `LOG-${auditLog.length + 1}`,
    timestamp: new Date().toISOString(),
    agent,
    event,
    details: String(details)
  };

  auditLog.push(entry);

  if (currentPlan) {
    currentPlan.audit = auditLog;
  }

  return entry;
}

/* ============================================================
   4. INPUT VALIDATION
============================================================ */

function validateEvent(event) {
  const errors = [];

  if (typeof event.name !== "string" ||
      event.name.trim().length < 3 ||
      event.name.trim().length > 120) {
    errors.push("Event name must be between 3 and 120 characters.");
  }

  if (typeof event.type !== "string" ||
      !event.type.trim()) {
    errors.push("Select a valid event type.");
  }

  if (!Number.isSafeInteger(event.attendees) ||
      event.attendees < 1 ||
      event.attendees > 100000) {
    errors.push("Attendees must be a whole number from 1 to 100,000.");
  }

  if (!Number.isSafeInteger(event.days) ||
      event.days < 1 ||
      event.days > 365) {
    errors.push("Duration must be a whole number from 1 to 365 days.");
  }

  if (!Number.isSafeInteger(event.budget) ||
      event.budget < 1 ||
      event.budget > 1000000000000) {
    errors.push("Budget must be a positive whole number within the supported limit.");
  }

  if (!Array.isArray(event.objectives) ||
      event.objectives.length === 0 ||
      event.objectives.length > 20) {
    errors.push("Provide between 1 and 20 event objectives.");
  }

  if (Array.isArray(event.objectives)) {
    event.objectives.forEach((objective, index) => {
      if (
        typeof objective !== "string" ||
        objective.trim().length < 2 ||
        objective.length > 300
      ) {
        errors.push(`Objective ${index + 1} is invalid.`);
      }
    });
  }

  return {
    valid: errors.length === 0,
    errors
  };
}

function readEvent() {
  const rawBudget = $("budget")?.value ?? "";
  const rawAttendees = $("attendees")?.value ?? "";
  const rawDays = $("days")?.value ?? "";

  if (
    !String(rawBudget).trim() ||
    !String(rawAttendees).trim() ||
    !String(rawDays).trim()
  ) {
    throw new Error("Complete all required numeric fields.");
  }

  const event = {
    name: $("eventName")?.value.trim() || "",
    type: $("eventType")?.value || "",
    attendees: Number(rawAttendees),
    days: Number(rawDays),
    budget: Number(rawBudget),
    objectives: ($("objectives")?.value || "")
      .split(/[,;\n]/)
      .map(item => item.trim())
      .filter(Boolean)
  };

  const result = validateEvent(event);

  if (!result.valid) {
    throw new Error(result.errors.join("\n"));
  }

  return event;
}

/* ============================================================
   5. AGENT 1 — MASTERMIND
   Task planning and dependency intelligence
============================================================ */

function generateTasks(event) {
  const scale = event.attendees > 1000 ? 1.25 : 1;

  return [
    {
      id: "T1",
      name: "Venue & Permissions",
      description: "Secure venue, approvals and event permissions.",
      duration: Math.ceil(2 * scale),
      dependencies: [],
      status: "pending",
      priority: "High",
      owner: "Mastermind"
    },
    {
      id: "T2",
      name: "Vendor Procurement",
      description: "Confirm catering, production and service vendors.",
      duration: Math.ceil(3 * scale),
      dependencies: ["T1"],
      status: "pending",
      priority: "High",
      owner: "Workhorse"
    },
    {
      id: "T3",
      name: "Registration & Invitations",
      description: "Prepare invitations, registration and attendee communication.",
      duration: Math.ceil(3 * scale),
      dependencies: [],
      status: "pending",
      priority: "High",
      owner: "Mastermind"
    },
    {
      id: "T4",
      name: "Logistics & Equipment",
      description: "Arrange equipment, transport, staffing and logistics.",
      duration: Math.ceil(2 * scale),
      dependencies: ["T1"],
      status: "pending",
      priority: "Medium",
      owner: "Workhorse"
    },
    {
      id: "T5",
      name: "Event Execution Readiness",
      description: "Complete final checks and coordinate event operations.",
      duration: 1,
      dependencies: ["T2", "T3", "T4"],
      status: "pending",
      priority: "Critical",
      owner: "Mastermind"
    },
    {
      id: "T6",
      name: "Feedback & Closure",
      description: "Collect feedback, reconcile expenses and close the event.",
      duration: 1,
      dependencies: ["T5"],
      status: "pending",
      priority: "Medium",
      owner: "Devil's Advocate"
    }
  ];
}

/* ============================================================
   6. GRAPH ENGINE
============================================================ */

function validateGraph(tasks) {
  if (!Array.isArray(tasks) || tasks.length === 0) {
    return {
      valid: false,
      order: [],
      errors: ["Task list is empty."]
    };
  }

  const errors = [];
  const ids = tasks.map(task => task.id);

  if (new Set(ids).size !== ids.length) {
    errors.push("Duplicate task identifiers detected.");
  }

  const idSet = new Set(ids);

  tasks.forEach(task => {
    if (!task.id || typeof task.id !== "string") {
      errors.push("Every task needs a valid string ID.");
    }

    if (!Number.isFinite(task.duration) || task.duration <= 0) {
      errors.push(`Invalid duration for ${task.id}.`);
    }

    if (!Array.isArray(task.dependencies)) {
      errors.push(`Invalid dependencies for ${task.id}.`);
      return;
    }

    if (task.dependencies.includes(task.id)) {
      errors.push(`${task.id} cannot depend on itself.`);
    }

    task.dependencies.forEach(dependency => {
      if (!idSet.has(dependency)) {
        errors.push(`Missing dependency ${dependency} for ${task.id}.`);
      }
    });
  });

  if (errors.length) {
    return { valid: false, order: [], errors };
  }

  const indegree = {};
  const outgoing = {};

  tasks.forEach(task => {
    indegree[task.id] = task.dependencies.length;
    outgoing[task.id] = [];
  });

  tasks.forEach(task => {
    task.dependencies.forEach(dependency => {
      outgoing[dependency].push(task.id);
    });
  });

  const queue = tasks
    .filter(task => indegree[task.id] === 0)
    .map(task => task.id);

  const order = [];

  while (queue.length) {
    const id = queue.shift();
    order.push(id);

    outgoing[id].forEach(next => {
      indegree[next]--;

      if (indegree[next] === 0) {
        queue.push(next);
      }
    });
  }

  if (order.length !== tasks.length) {
    errors.push("Dependency cycle detected.");
  }

  return {
    valid: errors.length === 0,
    order,
    errors
  };
}

/* ============================================================
   7. DYNAMIC CRITICAL PATH ALGORITHM
   Works with different valid DAGs.
============================================================ */

function calculateCriticalPath(tasks) {
  const graph = validateGraph(tasks);

  assert(
    graph.valid,
    graph.errors.join(" ")
  );

  const taskMap = Object.fromEntries(
    tasks.map(task => [task.id, task])
  );

  const earliestStart = {};
  const earliestFinish = {};

  graph.order.forEach(id => {
    const task = taskMap[id];

    const start = task.dependencies.length
      ? Math.max(
          ...task.dependencies.map(dep => earliestFinish[dep])
        )
      : 0;

    earliestStart[id] = start;
    earliestFinish[id] = start + task.duration;
  });

  const projectDuration = Math.max(
    ...Object.values(earliestFinish)
  );

  const latestStart = {};
  const latestFinish = {};

  [...graph.order].reverse().forEach(id => {
    const task = taskMap[id];

    const successors = tasks.filter(
      item => item.dependencies.includes(id)
    );

    const finish = successors.length
      ? Math.min(
          ...successors.map(item => latestStart[item.id])
        )
      : projectDuration;

    latestFinish[id] = finish;
    latestStart[id] = finish - task.duration;
  });

  const slack = {};

  tasks.forEach(task => {
    slack[task.id] =
      latestStart[task.id] - earliestStart[task.id];
  });

  const criticalTasks = tasks
    .filter(task => slack[task.id] === 0)
    .map(task => task.id);

  // Reconstruct one longest path.
  const endingTasks = tasks
    .filter(task => earliestFinish[task.id] === projectDuration);

  let current = endingTasks[0]?.id;
  const criticalPath = [];

  while (current) {
    criticalPath.unshift(current);

    const task = taskMap[current];

    const predecessors = task.dependencies
      .filter(dep =>
        earliestFinish[dep] === earliestStart[current]
      );

    current = predecessors[0] || null;
  }

  return {
    duration: projectDuration,
    path: criticalPath,
    criticalTasks,
    earliestStart,
    earliestFinish,
    latestStart,
    latestFinish,
    slack,
    graphOrder: graph.order
  };
}

/* ============================================================
   8. INDEPENDENT PATH VERIFICATION
   Brute-force reference for small test graphs.
============================================================ */

function referenceLongestPath(tasks) {
  const graph = validateGraph(tasks);
  assert(graph.valid, "Reference graph invalid.");

  const taskMap = Object.fromEntries(
    tasks.map(task => [task.id, task])
  );

  const memo = {};

  function longestTo(id) {
    if (memo[id] !== undefined) return memo[id];

    const task = taskMap[id];

    if (!task.dependencies.length) {
      memo[id] = task.duration;
      return memo[id];
    }

    memo[id] = task.duration + Math.max(
      ...task.dependencies.map(longestTo)
    );

    return memo[id];
  }

  return Math.max(...tasks.map(task => longestTo(task.id)));
}

/* ============================================================
   9. AGENT 2 — WORKHORSE
   Budget and resource intelligence
============================================================ */

function allocateBudget(event) {
  const operatingBudget = Math.floor(event.budget * 0.8);
  const reserve = event.budget - operatingBudget;

  const percentages = [
    { category: "Venue & Permissions", percentage: 25 },
    { category: "Vendor Procurement", percentage: 30 },
    { category: "Logistics & Equipment", percentage: 20 },
    { category: "Marketing & Registration", percentage: 15 },
    { category: "Staff & Operations", percentage: 10 }
  ];

  let remaining = operatingBudget;

  const allocations = percentages.map((item, index) => {
    const amount = index === percentages.length - 1
      ? remaining
      : Math.floor(operatingBudget * item.percentage / 100);

    remaining -= amount;

    return {
      ...item,
      amount
    };
  });

  const totalAllocated = allocations.reduce(
    (sum, item) => sum + item.amount,
    0
  );

  return {
    total: event.budget,
    operatingBudget,
    reserve,
    allocations,
    totalAllocated,
    balanced:
      totalAllocated === operatingBudget &&
      operatingBudget + reserve === event.budget,
    reservePercentage: event.budget > 0
      ? reserve / event.budget * 100
      : 0
  };
}

/* ============================================================
   10. AGENT 3 — DEVIL'S ADVOCATE
   Risk analysis and mitigation
============================================================ */

function generateRisks(event, schedule, budget) {
  const risks = [
    {
      title: "Budget Overrun",
      category: "Financial",
      probability: 3,
      impact: 4,
      mitigation: "Track commitments and maintain the contingency reserve."
    },
    {
      title: "Vendor Delay",
      category: "Operational",
      probability: 3,
      impact: 4,
      mitigation: "Confirm vendors early and maintain backup suppliers."
    },
    {
      title: "Registration Shortfall",
      category: "Attendance",
      probability: 2,
      impact: 3,
      mitigation: "Track registrations and improve attendee outreach."
    }
  ];

  if (event.attendees > 500) {
    risks.push({
      title: "Crowd Management",
      category: "Safety",
      probability: 3,
      impact: 5,
      mitigation: "Use entry controls, trained staff and emergency procedures."
    });
  }

  if (!schedule.feasible) {
    risks.push({
      title: "Schedule Compression",
      category: "Scheduling",
      probability: 4,
      impact: 4,
      mitigation: "Extend the timeline or add resources to critical tasks."
    });
  }

  if (event.budget / event.attendees < 500) {
    risks.push({
      title: "Low Per-Attendee Budget",
      category: "Financial",
      probability: 4,
      impact: 4,
      mitigation: "Review scope and prioritise essential event spending."
    });
  }

  if (budget.reservePercentage < 20) {
    risks.push({
      title: "Insufficient Contingency",
      category: "Financial",
      probability: 4,
      impact: 5,
      mitigation: "Increase the contingency reserve to at least 20%."
    });
  }

  return risks.map((risk, index) => {
    const score = risk.probability * risk.impact;

    return {
      id: `R${index + 1}`,
      ...risk,
      score,
      severity:
        score >= 15 ? "Critical" :
        score >= 9 ? "High" :
        "Moderate"
    };
  });
}

/* ============================================================
   11. SCHEDULE INTELLIGENCE
============================================================ */

function evaluateSchedule(event, critical) {
  const feasible = critical.duration <= event.days;

  return {
    availableDays: event.days,
    requiredDays: critical.duration,
    feasible,
    buffer: event.days - critical.duration,
    message: feasible
      ? `Schedule has ${event.days - critical.duration} day(s) of buffer.`
      : `Schedule requires ${critical.duration - event.days} additional day(s).`
  };
}

/* ============================================================
   12. AGENT EXPLAINABILITY
============================================================ */

function buildAgentReports(event, tasks, critical, budget, risks, schedule) {
  const reports = [];

  const criticalNames = critical.path.map(id =>
    tasks.find(task => task.id === id)?.name || id
  );

  reports.push({
    agent: "Mastermind",
    status: "Analysis complete",
    decision: schedule.feasible
      ? "Proposed timeline is achievable."
      : "Proposed timeline requires revision.",
    evidence: [
      `${tasks.length} tasks generated.`,
      `${critical.duration} days calculated for the critical path.`,
      `Critical sequence: ${criticalNames.join(" → ")}.`,
      `${critical.criticalTasks.length} critical task(s) identified.`
    ],
    recommendation: schedule.feasible
      ? "Protect critical tasks and use available schedule buffer wisely."
      : "Extend the deadline or reduce task duration through additional resources."
  });

  reports.push({
    agent: "Workhorse",
    status: "Budget analysis complete",
    decision: budget.balanced
      ? "Budget allocations balance exactly."
      : "Budget allocation mismatch detected.",
    evidence: [
      `Total budget: ${money(budget.total)}.`,
      `Operating budget: ${money(budget.operatingBudget)}.`,
      `Contingency reserve: ${money(budget.reserve)}.`,
      `Reserve percentage: ${budget.reservePercentage.toFixed(1)}%.`
    ],
    recommendation: "Monitor actual spending against each allocation and protect contingency funds."
  });

  const criticalRisks = risks.filter(r => r.severity === "Critical");
  const highRisks = risks.filter(r => r.severity === "High");

  reports.push({
    agent: "Devil's Advocate",
    status: "Risk analysis complete",
    decision: criticalRisks.length
      ? `${criticalRisks.length} critical risk(s) need attention.`
      : highRisks.length
        ? `${highRisks.length} high-priority risk(s) need monitoring.`
        : "No critical risks detected.",
    evidence: [
      `${risks.length} risks evaluated.`,
      `${criticalRisks.length} critical risk(s).`,
      `${highRisks.length} high-priority risk(s).`,
      `Highest risk score: ${Math.max(...risks.map(r => r.score))}/25.`
    ],
    recommendation: criticalRisks.length
      ? `Prioritise mitigation for ${criticalRisks.map(r => r.title).join(", ")}.`
      : "Review the risk register regularly and confirm mitigation owners."
  });

  return reports;
}

/* ============================================================
   13. ORCHESTRATOR
============================================================ */

function makeFinalDecision(budget, schedule, risks) {
  const criticalRisks = risks.filter(
    risk => risk.severity === "Critical"
  );

  const highRisks = risks.filter(
    risk => risk.severity === "High"
  );

  const approved =
    budget.balanced &&
    schedule.feasible &&
    criticalRisks.length === 0;

  const issues = [];

  if (!budget.balanced) {
    issues.push("Budget allocation mismatch.");
  }

  if (!schedule.feasible) {
    issues.push("Schedule is not feasible.");
  }

  if (criticalRisks.length) {
    issues.push(`${criticalRisks.length} critical risk(s) detected.`);
  }

  if (highRisks.length) {
    issues.push(`${highRisks.length} high-priority risk(s) require monitoring.`);
  }

  return {
    approved,
    status: approved ? "APPROVED" : "REVIEW REQUIRED",
    issues,
    decisions: [
      {
        agent: "Mastermind",
        decision: schedule.feasible
          ? "Timeline accepted"
          : "Timeline revision recommended",
        reasoning: schedule.message
      },
      {
        agent: "Workhorse",
        decision: budget.balanced
          ? "Budget accepted"
          : "Budget correction required",
        reasoning: `${money(budget.operatingBudget)} operating allocation and ${money(budget.reserve)} reserve.`
      },
      {
        agent: "Devil's Advocate",
        decision: criticalRisks.length
          ? "Critical risk mitigation required"
          : "Risk register reviewed",
        reasoning: `${criticalRisks.length} critical and ${highRisks.length} high-priority risks.`
      },
      {
        agent: "Orchestrator",
        decision: approved
          ? "Plan approved"
          : "Review required",
        reasoning: approved
          ? "Budget, schedule and critical risk conditions are acceptable."
          : issues.join(" ")
      }
    ]
  };
}

/* ============================================================
   14. MASTER PLANNING ENGINE
============================================================ */

function createPlan(event) {
  auditLog = [];

  log(
    "Mastermind",
    "PLAN_CREATED",
    `${event.name}: ${event.attendees} attendees.`
  );

  const tasks = generateTasks(event);

  log(
    "Mastermind",
    "TASKS_GENERATED",
    `${tasks.length} tasks generated.`
  );

  const graph = validateGraph(tasks);

  assert(graph.valid, graph.errors.join(" "));

  log(
    "Mastermind",
    "GRAPH_VALIDATED",
    "Dependency graph is valid and acyclic."
  );

  const critical = calculateCriticalPath(tasks);

  log(
    "Mastermind",
    "CRITICAL_PATH_ANALYSED",
    `${critical.duration} days calculated.`
  );

  const budget = allocateBudget(event);

  log(
    "Workhorse",
    "RESOURCES_ALLOCATED",
    `${money(budget.operatingBudget)} operating budget.`
  );

  const schedule = evaluateSchedule(event, critical);

  log(
    "Mastermind",
    "SCHEDULE_EVALUATED",
    schedule.message
  );

  const risks = generateRisks(event, schedule, budget);

  log(
    "Devil's Advocate",
    "RISK_REVIEW",
    `${risks.length} risks identified.`
  );

  const agentReports = buildAgentReports(
    event,
    tasks,
    critical,
    budget,
    risks,
    schedule
  );

  const negotiation = makeFinalDecision(
    budget,
    schedule,
    risks
  );

  log(
    "Orchestrator",
    "DECISION_RECORDED",
    negotiation.status
  );

  return {
    version: "5.0",
    event,
    tasks,
    graph,
    critical,
    budget,
    schedule,
    risks,
    agentReports,
    negotiation,
    tests: [],
    audit: auditLog,
    createdAt: new Date().toISOString()
  };
}

/* ============================================================
   15. AUTOMATED QUALITY ASSURANCE
============================================================ */

function runTests(plan) {
  const results = [];

  function test(name, callback) {
    try {
      callback();
      results.push({
        name,
        passed: true,
        message: "PASS"
      });
    } catch (error) {
      results.push({
        name,
        passed: false,
        message: error.message
      });
    }
  }

  test("Event input valid", () => {
    assert(validateEvent(plan.event).valid, "Event validation failed.");
  });

  test("Event name retained", () => {
    assert(plan.event.name.length >= 3, "Event name missing.");
  });

  test("Objectives retained", () => {
    assert(plan.event.objectives.length > 0, "Objectives missing.");
  });

  test("Task list populated", () => {
    assert(plan.tasks.length > 0, "No tasks generated.");
  });

  test("Task identifiers unique", () => {
    const ids = plan.tasks.map(t => t.id);
    assert(new Set(ids).size === ids.length, "Duplicate IDs.");
  });

  test("All dependencies exist", () => {
    const ids = new Set(plan.tasks.map(t => t.id));

    plan.tasks.forEach(task => {
      task.dependencies.forEach(dep => {
        assert(ids.has(dep), `Missing dependency ${dep}.`);
      });
    });
  });

  test("Dependency graph acyclic", () => {
    assert(plan.graph.valid, "Graph is invalid.");
  });

  test("Topological order valid", () => {
    const position = {};

    plan.graph.order.forEach((id, index) => {
      position[id] = index;
    });

    plan.tasks.forEach(task => {
      task.dependencies.forEach(dep => {
        assert(
          position[dep] < position[task.id],
          "Dependency order violation."
        );
      });
    });
  });

  test("Parallel tasks supported", () => {
    assert(
      plan.tasks.find(t => t.id === "T1").dependencies.length === 0 &&
      plan.tasks.find(t => t.id === "T3").dependencies.length === 0,
      "Parallel tasks not supported."
    );
  });

  test("Critical path calculated", () => {
    assert(plan.critical.duration > 0, "Duration invalid.");
    assert(plan.critical.path.length > 0, "Path missing.");
  });

  test("Critical path independently verified", () => {
    const reference = referenceLongestPath(plan.tasks);

    assert(
      reference === plan.critical.duration,
      `Expected ${reference}, got ${plan.critical.duration}.`
    );
  });

  test("Critical task slack equals zero", () => {
    plan.critical.criticalTasks.forEach(id => {
      assert(
        plan.critical.slack[id] === 0,
        `${id} has non-zero slack.`
      );
    });
  });

  test("Budget allocations balance exactly", () => {
    assert(
      plan.budget.totalAllocated === plan.budget.operatingBudget,
      "Allocation mismatch."
    );
  });

  test("Budget and reserve equal total", () => {
    assert(
      plan.budget.operatingBudget + plan.budget.reserve === plan.budget.total,
      "Budget total mismatch."
    );
  });

  test("Contingency reserve at least 20%", () => {
    assert(
      plan.budget.reserve >= plan.budget.total * 0.20,
      "Reserve below 20%."
    );
  });

  test("No negative budget allocations", () => {
    plan.budget.allocations.forEach(item => {
      assert(item.amount >= 0, "Negative allocation.");
    });
  });

  test("Budget percentages total 100", () => {
    const total = plan.budget.allocations.reduce(
      (sum, item) => sum + item.percentage,
      0
    );

    assert(total === 100, "Percentages do not total 100.");
  });

  test("Risk register populated", () => {
    assert(plan.risks.length > 0, "No risks.");
  });

  test("Risk scores mathematically valid", () => {
    plan.risks.forEach(risk => {
      assert(
        risk.score === risk.probability * risk.impact,
        `Invalid score: ${risk.id}.`
      );
    });
  });

  test("Risk probability and impact within range", () => {
    plan.risks.forEach(risk => {
      assert(
        risk.probability >= 1 &&
        risk.probability <= 5 &&
        risk.impact >= 1 &&
        risk.impact <= 5,
        "Risk rating outside range."
      );
    });
  });

  test("Task durations positive", () => {
    plan.tasks.forEach(task => {
      assert(task.duration > 0, "Invalid task duration.");
    });
  });

  test("Schedule feasibility evaluated", () => {
    assert(
      typeof plan.schedule.feasible === "boolean",
      "Schedule status missing."
    );
  });

  test("Agent reports generated", () => {
    assert(plan.agentReports.length === 3, "Agent reports missing.");
  });

  test("Agent evidence is present", () => {
    plan.agentReports.forEach(report => {
      assert(
        Array.isArray(report.evidence) && report.evidence.length > 0,
        `${report.agent} evidence missing.`
      );
    });
  });

  test("Orchestrator decisions generated", () => {
    assert(
      plan.negotiation.decisions.length === 4,
      "Orchestrator decisions missing."
    );
  });

  test("Initial tasks pending", () => {
    plan.tasks.forEach(task => {
      assert(task.status === "pending", "Task state incorrect.");
    });
  });

  test("Invalid event name rejected", () => {
    const invalid = validateEvent({
      ...plan.event,
      name: "A"
    });

    assert(!invalid.valid, "Invalid name was accepted.");
  });

  test("Invalid attendee count rejected", () => {
    const invalid = validateEvent({
      ...plan.event,
      attendees: -1
    });

    assert(!invalid.valid, "Invalid attendees accepted.");
  });

  test("Invalid budget rejected", () => {
    const invalid = validateEvent({
      ...plan.event,
      budget: 0
    });

    assert(!invalid.valid, "Invalid budget accepted.");
  });

  test("Self-dependency rejected", () => {
    const invalid = validateGraph([
      {
        id: "A",
        duration: 1,
        dependencies: ["A"]
      }
    ]);

    assert(!invalid.valid, "Self-dependency accepted.");
  });

  test("Circular dependency rejected", () => {
    const invalid = validateGraph([
      { id: "A", duration: 1, dependencies: ["B"] },
      { id: "B", duration: 1, dependencies: ["A"] }
    ]);

    assert(!invalid.valid, "Cycle was accepted.");
  });

  test("Missing dependency rejected", () => {
    const invalid = validateGraph([
      { id: "A", duration: 1, dependencies: ["UNKNOWN"] }
    ]);

    assert(!invalid.valid, "Missing dependency accepted.");
  });

  test("Independent critical path fixture", () => {
    const fixture = [
      { id: "A", duration: 2, dependencies: [] },
      { id: "B", duration: 4, dependencies: ["A"] },
      { id: "C", duration: 7, dependencies: [] },
      { id: "D", duration: 1, dependencies: ["B", "C"] }
    ];

    const calculated = calculateCriticalPath(fixture);
    const reference = referenceLongestPath(fixture);

    assert(
      calculated.duration === 8 &&
      reference === 8,
      "Independent graph calculation incorrect."
    );
  });

  test("Export data serializable", () => {
    const output = JSON.stringify(plan);
    assert(output.length > 0, "Empty export.");
    JSON.parse(output);
  });

  return results;
}

/* ============================================================
   16. TASK MANAGEMENT
============================================================ */

function canStartTask(task, tasks) {
  return task.dependencies.every(dependency => {
    const required = tasks.find(item => item.id === dependency);

    return required && required.status === "completed";
  });
}

function updateTask(taskId, completed) {
  if (!currentPlan) return;

  const task = currentPlan.tasks.find(t => t.id === taskId);

  if (!task) return;

  if (completed && !canStartTask(task, currentPlan.tasks)) {
    showError("Complete all dependencies before completing this task.");
    renderTasks();
    return;
  }

  task.status = completed ? "completed" : "pending";

  log(
    task.owner || "Workhorse",
    completed ? "TASK_COMPLETED" : "TASK_REOPENED",
    `${task.id}: ${task.name}`
  );

  renderTasks();
  renderAudit();
}

/* ============================================================
   17. METRICS
============================================================ */

function renderMetrics() {
  if (!currentPlan) return;

  const completed = currentPlan.tasks.filter(
    task => task.status === "completed"
  ).length;

  const progress = Math.round(
    completed / currentPlan.tasks.length * 100
  );

  const metrics = [
    ["Attendees", currentPlan.event.attendees.toLocaleString("en-IN")],
    ["Total Budget", money(currentPlan.event.budget)],
    ["Critical Path", `${currentPlan.critical.duration} days`],
    ["Completion", `${progress}%`]
  ];

  setHTML("metrics", metrics.map(([label, value]) => `
    <div class="metric-card">
      <span class="metric-label">${escapeHTML(label)}</span>
      <strong class="metric-value">${escapeHTML(value)}</strong>
    </div>
  `).join(""));

  setText(
    "progress-label",
    `${completed} of ${currentPlan.tasks.length} tasks completed`
  );

  const bar = $("progress-bar");

  if (bar) {
    bar.style.width = `${progress}%`;
    bar.setAttribute("aria-valuenow", String(progress));
  }
}

/* ============================================================
   18. TASK RENDERING
============================================================ */

function renderTasks() {
  if (!currentPlan) return;

  setHTML("tasks", currentPlan.tasks.map(task => {
    const unlocked = canStartTask(task, currentPlan.tasks);
    const completed = task.status === "completed";

    return `
      <div class="task-card ${completed ? "completed" : ""}">
        <div class="task-main">
          <label class="task-check">
            <input
              type="checkbox"
              data-task-id="${escapeHTML(task.id)}"
              ${completed ? "checked" : ""}
              ${!unlocked && !completed ? "disabled" : ""}
              aria-label="Complete ${escapeHTML(task.name)}"
            />
            <span>
              <strong>${escapeHTML(task.name)}</strong>
              <small>${escapeHTML(task.description)}</small>
            </span>
          </label>
        </div>

        <div class="task-meta">
          <span>${escapeHTML(task.id)}</span>
          <span>${task.duration} day(s)</span>
          <span>${escapeHTML(task.priority)}</span>
          <span>${completed ? "Completed" : unlocked ? "Available" : "Locked"}</span>
        </div>

        <small class="task-dependencies">
          ${
            task.dependencies.length
              ? `Depends on: ${escapeHTML(task.dependencies.join(", "))}`
              : "No dependencies"
          }
        </small>
      </div>
    `;
  }).join(""));

  $("tasks")?.querySelectorAll("[data-task-id]").forEach(input => {
    input.addEventListener("change", event => {
      updateTask(
        event.currentTarget.dataset.taskId,
        event.currentTarget.checked
      );
    });
  });

  renderMetrics();
}

/* ============================================================
   19. BUDGET RENDERING
============================================================ */

function renderBudget() {
  const budget = currentPlan.budget;

  setHTML("budget-summary", `
    <div class="budget-total">
      <span>Total budget</span>
      <strong>${money(budget.total)}</strong>
    </div>
    <div class="budget-total">
      <span>Operating budget</span>
      <strong>${money(budget.operatingBudget)}</strong>
    </div>
    <div class="budget-total">
      <span>Contingency reserve</span>
      <strong>${money(budget.reserve)}</strong>
    </div>
  `);

  setHTML("budgetPlan", budget.allocations.map(item => `
    <div class="budget-row">
      <div class="budget-row-heading">
        <span>${escapeHTML(item.category)}</span>
        <strong>${money(item.amount)}</strong>
      </div>
      <div class="budget-track">
        <div class="budget-fill" style="width:${item.percentage}%"></div>
      </div>
      <small>${item.percentage}% of operating budget</small>
    </div>
  `).join(""));
}

/* ============================================================
   20. CRITICAL PATH RENDERING
============================================================ */

function renderCriticalPath() {
  const schedule = currentPlan.schedule;
  const critical = currentPlan.critical;

  setText(
    "schedule-tag",
    schedule.feasible ? "FEASIBLE" : "REVIEW REQUIRED"
  );

  setText(
    "schedule-summary",
    `${schedule.requiredDays} days required · ${schedule.availableDays} days available · ${schedule.message}`
  );

  setHTML("critical-path", `
    <div class="critical-path-list">
      ${critical.path.map((id, index) => {
        const task = currentPlan.tasks.find(t => t.id === id);

        return `
          <div class="critical-step">
            <span>${index + 1}</span>
            <strong>${escapeHTML(task?.name || id)}</strong>
            <small>${task?.duration || 0} day(s)</small>
          </div>
        `;
      }).join("")}
    </div>
    <p><strong>Total critical path:</strong> ${critical.duration} days</p>
    <p><strong>Critical tasks:</strong> ${escapeHTML(critical.criticalTasks.join(", "))}</p>
  `);
}

/* ============================================================
   21. RISK RENDERING
============================================================ */

function renderRisks() {
  const risks = currentPlan.risks;

  setText("risk-count", `${risks.length} risks identified`);

  setText(
    "risk-summary",
    `${risks.filter(r => r.severity === "Critical").length} critical · ${
      risks.filter(r => r.severity === "High").length
    } high-priority`
  );

  setHTML("risks", risks.map(risk => `
    <div class="risk-card">
      <div class="risk-heading">
        <strong>${escapeHTML(risk.title)}</strong>
        <span class="risk-severity">${escapeHTML(risk.severity)}</span>
      </div>
      <small>
        ${escapeHTML(risk.category)} · Score ${risk.score}/25
      </small>
      <p>${escapeHTML(risk.mitigation)}</p>
    </div>
  `).join(""));
}

/* ============================================================
   22. AGENT EXPLAINABILITY RENDERING
============================================================ */

function renderDecisions() {
  const reports = currentPlan.agentReports;

  const reportHTML = reports.map(report => `
    <div class="decision-card">
      <strong>${escapeHTML(report.agent)}</strong>
      <p>${escapeHTML(report.decision)}</p>
      <small>${escapeHTML(report.status)}</small>

      <p><strong>Evidence</strong></p>
      <ul>
        ${report.evidence.map(item =>
          `<li>${escapeHTML(item)}</li>`
        ).join("")}
      </ul>

      <p><strong>Recommendation</strong></p>
      <p>${escapeHTML(report.recommendation)}</p>
    </div>
  `).join("");

  const orchestratorHTML = currentPlan.negotiation.decisions.map(
    decision => `
      <div class="decision-card">
        <strong>${escapeHTML(decision.agent)}</strong>
        <p>${escapeHTML(decision.decision)}</p>
        <small>${escapeHTML(decision.reasoning)}</small>
      </div>
    `
  ).join("");

  setHTML(
    "decisions",
    reportHTML + orchestratorHTML
  );
}

/* ============================================================
   23. AUTOMATED TEST RENDERING
============================================================ */

function renderTests() {
  const passed = testResults.filter(t => t.passed).length;
  const failed = testResults.length - passed;

  setText(
    "test-count",
    `${passed}/${testResults.length} passed`
  );

  setHTML("tests", testResults.map((result, index) => `
    <div class="test-row ${result.passed ? "pass" : "fail"}">
      <span>${index + 1}. ${escapeHTML(result.name)}</span>
      <strong>${result.passed ? "PASS" : "FAIL"}</strong>
      ${
        result.passed
          ? ""
          : `<small>${escapeHTML(result.message)}</small>`
      }
    </div>
  `).join(""));

  log(
    "Quality Assurance",
    "TEST_SUITE_COMPLETED",
    `${passed} passed, ${failed} failed.`
  );
}

/* ============================================================
   24. AUDIT RENDERING
============================================================ */

function renderAudit() {
  setHTML("audit", [...auditLog].reverse().map(entry => `
    <div class="audit-row">
      <div>
        <strong>${escapeHTML(entry.agent)}</strong>
        <span>${escapeHTML(entry.event)}</span>
      </div>
      <small>${escapeHTML(entry.details)}</small>
      <time>${escapeHTML(
        new Date(entry.timestamp).toLocaleString("en-IN")
      )}</time>
    </div>
  `).join(""));
}

/* ============================================================
   25. AGENT STATUS
============================================================ */

function renderAgentStatuses() {
  setText("master-status", "Completed");
  setText("work-status", "Completed");

  setText(
    "devil-status",
    currentPlan.negotiation.approved
      ? "Completed"
      : "Review required"
  );
}

/* ============================================================
   26. MAIN REPORT RENDERING
============================================================ */

function renderReport() {
  setText("report-title", currentPlan.event.name);
  setText("approval-status", currentPlan.negotiation.status);

  renderMetrics();
  renderTasks();
  renderBudget();
  renderCriticalPath();
  renderRisks();
  renderTests();
  renderDecisions();
  renderAudit();
  renderAgentStatuses();

  const results = $("results");

  if (results) {
    results.hidden = false;

    results.scrollIntoView({
      behavior: "smooth",
      block: "start"
    });
  }
}

/* ============================================================
   27. INITIALISATION
============================================================ */

function initialise() {
  if (isInitialising) return;

  isInitialising = true;

  try {
    const event = readEvent();

    currentPlan = createPlan(event);

    testResults = runTests(currentPlan);
    currentPlan.tests = testResults;

    const passed = testResults.filter(t => t.passed).length;
    const failed = testResults.length - passed;

    log(
      "Quality Assurance",
      "VALIDATION_COMPLETE",
      `${passed}/${testResults.length} tests passed.`
    );

    currentPlan.audit = auditLog;

    renderReport();

    if (failed > 0) {
      console.warn("TRIAD AI 5.0: Test failures detected.", testResults);
    } else {
      console.info("TRIAD AI 5.0: All tests passed.");
    }

  } catch (error) {
    console.error("TRIAD AI initialisation error:", error);
    showError(error.message || "Unable to initialise the planning engine.");
  } finally {
    isInitialising = false;
  }
}

/* ============================================================
   28. SAFE JSON EXPORT
============================================================ */

function exportPlan() {
  if (!currentPlan) {
    showError("Create a plan before exporting.");
    return;
  }

  try {
    log(
      "Orchestrator",
      "JSON_EXPORT_REQUESTED",
      "Planning report export initiated."
    );

    currentPlan.audit = auditLog;

    const exportData = {
      ...clone(currentPlan),
      exportedAt: new Date().toISOString()
    };

    const json = JSON.stringify(exportData, null, 2);

    const blob = new Blob(
      [json],
      { type: "application/json;charset=utf-8" }
    );

    const url = URL.createObjectURL(blob);
    const anchor = document.createElement("a");

    const safeName = currentPlan.event.name
      .normalize("NFKD")
      .replace(/[^a-z0-9]+/gi, "-")
      .replace(/^-+|-+$/g, "")
      .toLowerCase()
      .slice(0, 80) || "event";

    anchor.href = url;
    anchor.download = `triad-ai-${safeName}.json`;
    anchor.style.display = "none";

    document.body.appendChild(anchor);
    anchor.click();
    anchor.remove();

    setTimeout(() => URL.revokeObjectURL(url), 1000);

    log(
      "Orchestrator",
      "JSON_EXPORTED",
      "JSON export generated successfully."
    );

    currentPlan.audit = auditLog;
    renderAudit();

  } catch (error) {
    console.error("Export error:", error);
    showError("Export failed. Please try again.");
  }
}

/* ============================================================
   29. RESET ENGINE
============================================================ */

function resetPlan() {
  currentPlan = null;
  auditLog = [];
  testResults = [];

  $("event-form")?.reset();

  const results = $("results");

  if (results) results.hidden = true;

  setText("master-status", "Waiting");
  setText("work-status", "Waiting");
  setText("devil-status", "Waiting");

  window.scrollTo({
    top: 0,
    behavior: "smooth"
  });
}

/* ============================================================
   30. EVENT LISTENERS
============================================================ */

const eventForm = $("event-form");
const initButton = $("initBtn");

if (eventForm) {
  eventForm.addEventListener("submit", event => {
    event.preventDefault();
    initialise();
  });
}

if (initButton && !eventForm) {
  initButton.addEventListener("click", event => {
    event.preventDefault();
    initialise();
  });
}

$("exportBtn")?.addEventListener("click", event => {
  event.preventDefault();
  exportPlan();
});

$("newPlanBtn")?.addEventListener("click", event => {
  event.preventDefault();
  resetPlan();
});

/* ============================================================
   31. ENGINE STARTUP
============================================================ */

console.info(
  "TRIAD AI 5.0 — Multi-Agent Decision Intelligence Engine loaded."
);

log(
  "System",
  "ENGINE_READY",
  "Security, graph analysis, explainability and quality assurance modules loaded."
);
