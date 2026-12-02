Test Coverage
=============

What the tests say about the whole project, at both ends of the V: how many
**software requirements** have a test and whether it passed, and how many
**system requirements** are covered by tests once their chain is walked all the
way down::

   req <- satisfies - arch <- refines - swreq <- verifies - test <- results_for - test_result

This is the page form of the ``test_coverage`` insight
(``ubc script report:tests``). The insight renders its own standalone HTML
from ``reports/queries/testcov_*.cypher``; this page asks the same questions
with the same queries, written straight into the views below, so the answer
ships inside the documentation export instead of beside it.

**Every chart, table and diagram here is a Cypher query over the needs graph**,
in each directive's ``:cypher:`` option. ``ubc build html``
(``ubc script html``) evaluates them. Each directive also carries the portable
python spelling (``:types:``, ``:filter:``, ``:columns:``, the walk options),
which is what a Sphinx build reads, since Sphinx-Needs accepts ``:cypher:`` and
ignores it. Where a question is a *traversal* — "does a passing test reach this
requirement?" — there is no python spelling, so the Sphinx export shows a
simpler view there. Each such place says so.

The outcomes are those of the committed JUnit snapshot on the
:doc:`test report page </specs/_global/test_results>`, not of this build.

At a glance
-----------

.. needpie:: Recorded test outcomes
   :cypher: MATCH (n:test_result) RETURN n
   :types: test_result
   :labels: passed, failed, error, skipped
   :colors: #16A34A, #DC2626, #EA580C, #A3A3A3
   :legend:

   result == 'passed'
   result == 'failed'
   result == 'error'
   result == 'skipped'

.. needpie:: Software requirements with a verifying test
   :cypher: MATCH (n:swreq) RETURN n
   :types: swreq
   :labels: verified by a test, no test
   :colors: #16A34A, #EA580C
   :legend:

   verifies_back
   not verifies_back

Per stream
----------

A recorded result belongs to a stream through the test it ran. The Cypher scope
walks that chain (result → test → software requirement); the ``:types:`` beside
it counts every result, which is the same set here because every result in the
snapshot reaches a software requirement. The rows split on the test's module,
``tests.<stream>.*``.

.. needbar:: Recorded test outcomes per stream
   :cypher:
      MATCH (n:test_result)-[:results_for]->(:test)-[:verifies]->(:swreq)
      RETURN DISTINCT n
   :types: test_result
   :xlabels: FROM_DATA
   :ylabels: FROM_DATA
   :colors: #16A34A, #DC2626
   :stacked:
   :horizontal:
   :show_sum:
   :legend:
   :x_axis_title: recorded results

   , passed, not passed
   Cell protection, type == 'test_result' and result == 'passed' and classname.startswith('tests.cell_protection.'), type == 'test_result' and result != 'passed' and classname.startswith('tests.cell_protection.')
   State estimation, type == 'test_result' and result == 'passed' and classname.startswith('tests.state_estimation.'), type == 'test_result' and result != 'passed' and classname.startswith('tests.state_estimation.')
   Thermal management, type == 'test_result' and result == 'passed' and classname.startswith('tests.thermal_management.'), type == 'test_result' and result != 'passed' and classname.startswith('tests.thermal_management.')
   Isolation monitoring, type == 'test_result' and result == 'passed' and classname.startswith('tests.isolation_monitoring.'), type == 'test_result' and result != 'passed' and classname.startswith('tests.isolation_monitoring.')

.. needbar:: Software requirements with a test, per stream
   :cypher: MATCH (n:swreq) RETURN n
   :types: swreq
   :xlabels: FROM_DATA
   :ylabels: FROM_DATA
   :colors: #16A34A, #EA580C
   :stacked:
   :horizontal:
   :show_sum:
   :legend:
   :x_axis_title: software requirements

   , verified by a test, no test
   Cell protection, verifies_back and docname == 'specs/cell-protection/software_requirements', not verifies_back and docname == 'specs/cell-protection/software_requirements'
   State estimation, verifies_back and docname == 'specs/state-estimation/software_requirements', not verifies_back and docname == 'specs/state-estimation/software_requirements'
   Thermal management, verifies_back and docname == 'specs/thermal-management/software_requirements', not verifies_back and docname == 'specs/thermal-management/software_requirements'
   Isolation monitoring, verifies_back and docname == 'specs/isolation-monitoring/software_requirements', not verifies_back and docname == 'specs/isolation-monitoring/software_requirements'

Cell balancing has no row: its stream stops at the requirements, so it has no
software requirement and no test yet (see `Where the chain stops`_).

Software requirements — the bottom of the chain
-----------------------------------------------

One row per software requirement, with the tests that verify it and what their
recorded run said. A test **passes** when every result recorded for it passed,
**fails** when any did not, and is **not run** when it has no result. The
state is the worst that applies: *failing*, then *no test*, then *not run*,
then *passing*.

The Sphinx export shows the same requirements with the tests that verify them,
without the counts, which need the walk down to the results.

.. needtable::
   :cypher:
      MATCH (s:swreq)
      OPTIONAL MATCH (s)<-[:verifies]-(t:test)
      OPTIONAL MATCH (t)<-[:results_for]-(tr:test_result)
      WITH s, t, count(tr) AS runs,
           sum(CASE WHEN tr.result = 'passed' THEN 1 ELSE 0 END) AS ok
      WITH s,
           count(t) AS tests,
           sum(CASE WHEN runs > 0 AND ok = runs THEN 1 ELSE 0 END) AS passed,
           sum(CASE WHEN runs > ok THEN 1 ELSE 0 END) AS failed,
           sum(CASE WHEN t IS NOT NULL AND runs = 0 THEN 1 ELSE 0 END) AS not_run
      RETURN s.id AS ID, s.title AS Title,
             tests AS Tests, passed AS Passed, failed AS Failed, not_run AS `Not run`,
             CASE WHEN failed > 0 THEN 'failing'
                  WHEN tests = 0 THEN 'no test'
                  WHEN not_run > 0 THEN 'not run'
                  ELSE 'passing' END AS State
      ORDER BY ID
   :types: swreq
   :columns: id;title;verifies_back
   :style: table

System requirements — the top of the chain
------------------------------------------

One row per system requirement, seen from the end of its chain. *Software
requirements* counts those below it (through its architecture elements) and
*Tested* the ones with at least one test, so ``Tested = Software
requirements`` (and above zero) means it is **covered by tests all the way
down**. *Results* and *Failed* count the recorded runs of those tests.

- **failing evidence** — a test at the end of its chain has a non-passing result;
- **not covered** — no test at the end of its chain;
- **partly covered** — a software requirement below it has no test, or a test
  has no recorded result, and nothing failed;
- **covered and passing** — everything below it is tested, and every test passed.

The Sphinx export lists the same requirements with the architecture elements
that satisfy them; the end-of-chain counts are a traversal and have no python
spelling.

.. needtable::
   :cypher:
      MATCH (r:req)
      OPTIONAL MATCH (r)<-[:satisfies]-(:arch)<-[:refines]-(s:swreq)
      WITH DISTINCT r, s
      OPTIONAL MATCH (s)<-[:verifies]-(t:test)
      OPTIONAL MATCH (t)<-[:results_for]-(tr:test_result)
      WITH r, s, count(DISTINCT t) AS s_tests, count(tr) AS s_runs,
           sum(CASE WHEN tr.result <> 'passed' THEN 1 ELSE 0 END) AS s_failed
      WITH r, count(s) AS swreqs,
           sum(CASE WHEN s_tests > 0 THEN 1 ELSE 0 END) AS tested,
           sum(s_tests) AS tests, sum(s_runs) AS results, sum(s_failed) AS failed
      RETURN r.id AS ID, r.title AS Title, coalesce(r.asil, '') AS ASIL,
             swreqs AS `Software requirements`, tested AS Tested,
             tests AS Tests, results AS Results, failed AS Failed,
             CASE WHEN failed > 0 THEN 'failing evidence'
                  WHEN tested = 0 THEN 'not covered'
                  WHEN tested < swreqs OR results < tests THEN 'partly covered'
                  ELSE 'covered and passing' END AS State
      ORDER BY ID
   :types: req
   :columns: id;title;asil;satisfied_by
   :style: table

Failing evidence
----------------

Every non-passing result, with the test it records, the software requirement
that test verifies and the system requirements that sit above it. These are
what turn a requirement's state to *failing* in the tables above.

.. needtable::
   :cypher:
      MATCH (tr:test_result)-[:results_for]->(t:test)-[:verifies]->(s:swreq)
      WHERE tr.result <> 'passed'
      OPTIONAL MATCH (s)-[:refines]->(:arch)-[:satisfies]->(r:req)
      RETURN tr AS Result, tr.result AS Outcome, t AS Test,
             s AS `Software requirement`, collect(DISTINCT r) AS Requirements
      ORDER BY Result
   :types: test_result
   :filter: result != 'passed'
   :columns: id;result;results_for
   :style: table

The same chains drawn up the V, from each failing result to the user story it
ultimately puts at risk. The diagram is the matched paths themselves; the
Sphinx export, which cannot walk them, draws the failing results alone.

.. needflow:: Failing evidence, up the V
   :cypher:
      MATCH p = (tr:test_result)-[:results_for]->(:test)-[:verifies]->(:swreq)
                -[:refines]->(:arch)-[:satisfies]->(:req)-[:traces_to]->(:user_story)
      WHERE tr.result <> 'passed'
      RETURN p
   :filter: type == 'test_result' and result != 'passed'
   :direction: LR
   :show_link_names:
   :align: center

Where the chain stops
---------------------

System requirements that **no test reaches**: nothing at the end of their
chain verifies them, whichever rung is missing. Each is drawn with the user
story it traces to and, in red, the gap the structural gate recorded against it
(see :doc:`/specs/_global/gaps`).

The Sphinx export selects the requirements with no architecture element at all
and the gaps — the same set while the only break in the chain is the missing
architecture of the cell-balancing stream.

.. needflow:: Requirements no test reaches
   :cypher:
      MATCH p = (r:req)-[:traces_to]->(:user_story)
      WHERE NOT (r)<-[:satisfies]-(:arch)<-[:refines]-(:swreq)<-[:verifies]-(:test)
      OPTIONAL MATCH g = (:gap)-[:gap_for]->(r)
      RETURN p, g
   :filter: (type == 'req' and not satisfies_back) or type == 'gap'
   :direction: LR
   :show_link_names:
   :align: center
