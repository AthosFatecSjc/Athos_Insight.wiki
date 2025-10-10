<details>
  <summary>
    <h2>🧩 BDD — Behavior-Driven Development</h2>
  </summary>
  <h3>🔹 Core Idea</h3>
  <p>Focuses on behavior and business value, not implementation details.</p>
  <p>Tests are written in a natural language style (Given–When–Then), often involving non-technical stakeholders.</p>

  <h3>🔹 How it differs from TDD</h3>
  <p>TDD: tests drive code design.</p>
  <p>BDD: scenarios drive behavior design and communication between devs, QA, and business.</p>

  <h3>🔹 Common Tools</h3>
  <p>Python: Behave, pytest-bdd</p>
  <p>Java: Cucumber, JBehave</p>
  <p>JavaScript: Jest + Cucumber.js</p>

  <h3> 🧠 Example</h3>
  <pre><code>
    Feature: User login 
      └── Scenario: Successful login
              ├── Given the user is on the login page
              ├── When they enter valid credentials
              └── Then they should see the dashboard
  </pre></code>
</details>

<details>
  <summary>
    <h2>⚙️ ATDD — Acceptance Test-Driven Development</h2>
  </summary>
  <h3>🔹 Core Idea</h3>
  <p>Write acceptance tests first, from the user's perspective, often collaboratively between devs, testers, and product owners.</p>

  <h3>🔹 How it differs</h3>
  <p>Tests define acceptance criteria.</p>
  <p>TDD: focuses on unit-level code.</p>
  <p>ATDD: works at system-level validation.</p>

  <h3>🔹 Tools</h3>
  <p>FitNesse, Robot Framework, Cucumber (also used for BDD).</p>
</details>

<details>
  <summary>
    <h2>🧱 FDD — Feature-Driven Development</h2>
  </summary>

  <h3>🔹 Core Idea</h3>
  <p>Develop software feature by feature — each feature follows a small design, code, and test cycle.</p>

  <h3>🔹 How it differs</h3>
  <p>Focus on delivering small, functional pieces.</p>
  <p>Testing happens after implementation (not before, like in TDD).</p>
  <p>Emphasizes planning and design upfront.</p>
</details>

<details>
  <summary>
    <h2>🧮 MDD / MDA — Model-Driven Development / Architecture</h2>
  </summary>
  
  <h3>🔹 Core Idea</h3>
  <p>Build abstract models (like UML diagrams) and generate code automatically.</p>
  <p>Testing validates model correctness, not line-by-line code.</p>

  <h3>🔹 How it differs</h3>
  <p>Code is derived from models, not hand-written first.</p>
  <p>Tests ensure model consistency rather than logic correctness.</p>
</details>

<details>
  <summary>
    <h2>🧩 Exploratory Testing (Non-scripted)</h2>
  </summary>

  <h3>🔹 Core Idea</h3>
  <p>Instead of predefined test cases, testers explore the system dynamically to find edge cases and unexpected behaviors.</p>

  <h3>🔹 How it differs</h3>
  <p>No formal structure.</p>
  <p>Focus on discovering unknowns and understanding system behavior.</p>
  <p>Complements, not replaces, TDD/unit testing.</p>
</details>

<details>
  <summary>
    <h2>🧰 CI/CD-Driven or Automation-First Testing</h2>
  </summary>
  
  <h3>🔹 Core Idea</h3>
  <p>Automate tests (unit, integration, regression) within the build pipeline — tests ensure continuous feedback, not necessarily driving design.</p>

  <h3>🔹 How it differs</h3>
  <p>Testing happens after code, but before deployment.</p>
  <p>Focuses on speed, reliability, and safety in deployment rather than code design.</p>
</details>

## ⚖️ Summary Comparison Table
| Methodology     |	Tests written   |	Focus                     |	Involves Business?  |	Test Level          |
| --              | --              | --                        | --                  | --                  |
| TDD             |	Before code     |	Code design               | No                  | Unit                |
| BDD             |	Before code     |	Behavior / collaboration  | Yes                 | Unit → Integration  |
| ATDD            |	Before code     |	Acceptance criteria       | Yes                 | System / End-to-End |
| FDD             |	After code      |	Feature delivery          | No                  | Unit / Integration  |
| MDD/MDA         | Before code     |	Model accuracy            | No                  | Model-level         |
| Exploratory     | After code      | Discovery                 | No                  | System              |
| CI/CD Testing   |	During pipeline | Automation & regression   | No                  | All levels          |

## Testing Implementation Suggestion
```mermaid
flowchart LR
    A(Sprint 1) -->| No tests | B[Sprint 2]
    B --> | Explratory and FDD | C[Sprint 3]
    C -->| TDD / BDD| F(Final Delivery)
```