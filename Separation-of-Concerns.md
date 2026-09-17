<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Notes: Separation of Concerns (SoC) in Salesforce — Coding with the Force</h1>
<h2>Intro</h2>
<p>Video explains the <strong>Separation of Concerns</strong> design principle and how to start applying it in a Salesforce org. This is a simplified introduction — deeper concepts (like the Apex Common framework, domain/selector layers) are covered in later episodes in the series.</p>
<hr>
<h2>When Should You Use SoC?</h2>
<ul>
<li><strong>If you write any code in your org</strong> — you should be using separation of concerns to some extent.</li>
<li>You don't necessarily need the full Apex Commons framework unless your org is large with many competing projects — but you should still follow the underlying <em>concept</em>.</li>
<li><strong>Config-only orgs</strong> (no custom code) don't really need this — Salesforce already handles separation of concerns internally for standard functionality.</li>
<li>Practical reality: the presenter has worked in ~20–25 Salesforce orgs and never seen one without custom code — so in practice, almost everyone should be using this.</li>
</ul>
<hr>
<h2>Why Should You Use SoC?</h2>
<p>Two major benefits:</p>
<ol>
<li>
<p><strong>Easier to update code in the future</strong></p>
<ul>
<li>New business requirements affecting business/service logic can be updated in one place.</li>
<li>Without SoC, the same change may need to be made in many different places — high risk, more effort, more error-prone.</li>
</ul>
</li>
<li>
<p><strong>Reduces the amount of code in your codebase</strong></p>
<ul>
<li>Common anti-pattern: business logic duplicated across multiple LWC/Aura controllers or Visualforce controllers.</li>
<li>Without SoC: a single business rule change might require updating logic in 15 different Apex controllers.</li>
<li>With SoC: logic lives in one class and is referenced everywhere it's needed.</li>
</ul>
</li>
</ol>
<p><strong>Summary:</strong> SoC = easier code changes + less duplicated code. Very worth it if you're going to be in an org long-term.</p>
<hr>
<h2>What Is Separation of Concerns?</h2>
<p>Analogy: think of it like a house with <strong>four family members</strong>, each with their own room/boundaries — each person handles their own "concerns" within their own space, without interference.</p>
<p>In software (any stack), there are traditionally <strong>4 layers</strong>:</p>
<ol>
<li>Presentation layer</li>
<li>Business logic layer</li>
<li>Data access layer</li>
<li>Database layer</li>
</ol>
<h3>Salesforce-Specific Layer Names</h3>
<p>Salesforce (popularized largely by <strong>Andrew Fawcett</strong>) uses its own terms for these layers:</p>

Layer | What It Contains
-- | --
Presentation Layer | Visualforce pages + Apex controllers, LWC, Aura components. Config-side: Flexipage layouts, Flows.
Service Layer | All business logic — implemented as Apex service classes. Can also include validation rules or workflow logic.
Domain Layer | Logic that must always run for a given object; includes Apex triggers and trigger handlers.
Selector Layer | Centralized, reusable way to query data for a given object — avoids duplicating SOQL everywhere.


<h3>Quick Recap</h3>
<ul>
<li><strong>Presentation layer</strong> → LWC, Aura, Visualforce, Apex controllers behind them.</li>
<li><strong>Service layer</strong> → Business-specific logic that needs to execute.</li>
<li><strong>Domain layer</strong> → Trigger handlers, triggers, default object-level logic.</li>
<li><strong>Selector layer</strong> → Simplified, reusable data querying for each object.</li>
</ul>
<hr>
<h2>Simple Code Example of SoC</h2>
<h3>The Scenario</h3>
<ul>
<li>A simple LWC sits on the <strong>Account</strong> object.</li>
<li>Clicking a button calculates <strong>projected opportunity profits</strong> based on related Opportunities, then updates the Account record with that value.</li>
</ul>
<h3>Initial (Non-SoC) Structure</h3>
<ul>
<li>LWC (button + paragraph) → calls JS controller method → calls Apex controller → Apex controller directly contains the "calculate projected profits" business logic.</li>
<li>Works fine as a one-off — but problems appear once other consumers need the same logic:
<ul>
<li>A <strong>trigger</strong> that needs to recalculate profits periodically.</li>
<li>A <strong>batch job</strong> that needs to run the same calculation overnight.</li>
</ul>
</li>
</ul>
<h3>Problems With Leaving Logic in the Controller</h3>
<ul>
<li>Business logic sitting inside a UI controller isn't a clean home for it — other automation shouldn't have to call <em>this</em> controller.</li>
<li>The controller method accepts a <strong>single Account Id</strong> — fine for a UI button, but not bulk-safe (batch/trigger context needs to process multiple records at once).</li>
</ul>
<h3>The Fix: Introduce a Service Layer</h3>
<ol>
<li>Create an <strong>Account Service</strong> class to hold the business logic.</li>
<li>Change the method to accept a <strong>Set of Account Ids</strong> instead of a single Id (bulkification).</li>
<li>Update the SOQL query to filter on the full set of Ids, not just one.</li>
<li>Update the loop and calculation logic to correctly compute profits per-account across the bulk set.</li>
</ol>
<h3>End Result</h3>
<ul>
<li>One centralized method (<code>AccountService.calculateProjectedOpportunityProfits(Set&lt;Id&gt; accountIds)</code>) that can be called from:
<ul>
<li>The original LWC/controller</li>
<li>Future triggers</li>
<li>Batch jobs</li>
<li>Integrations</li>
</ul>
</li>
<li>The controller becomes a thin wrapper:
<pre><code class="language-apex">return AccountService.calculateProjectedOpportunityProfits(new Set&lt;Id&gt;{ accountId });
</code></pre>Wrapped in a try/catch, throwing an <code>AuraHandledException</code> back to the UI as needed.</li>
</ul>
<h3>Why This Matters for Integrations</h3>
<ul>
<li>External integrations should call into a <strong>service layer</strong>, not a UI controller — a controller built for an LWC isn't an appropriate integration point.</li>
<li>Centralizing logic in the service layer makes it a clean, stable point of entry for any consumer (UI, batch, trigger, integration).</li>
</ul>
<h3>Bigger-Picture Benefit</h3>
<ul>
<li>When logic lives in one centralized service method, updates only need to happen in one place — regardless of whether the caller is a controller, batch class, or trigger.</li>
<li>Combining this with <strong>interfaces</strong> and other design patterns (mentioned as a preview of future episodes) makes it progressively easier to replace/extend this logic over time.</li>
</ul>
<hr>
<h2>Outro / What's Next</h2>
<ul>
<li>This was a deliberately simplified example — no Apex Commons framework yet.</li>
<li><strong>Next episode:</strong> goes deeper into the <strong>Domain Layer</strong> for separation of concerns in Salesforce.</li>
<li>Future episodes will cover the Service Layer and Selector Layer in more depth, along with more advanced patterns.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>