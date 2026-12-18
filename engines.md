expand subject 1, 2, 3, 4;

## 1. Registry, identity, and integration

```text
1  Registry, identity, and integration
   2  SUBJECT_VAR | Canonical research subjects and concepts
      3  Concept changes across releases
         4  change_kind          Rename, definition revision, merge, split, or retirement.
         4  predecessor_refs     Release-specific definitions before the change.
         4  successor_refs       Release-specific definitions after the change.
                                 A split can have several successors.
         4  selection_rule_ref   Evidence needed to select a successor for a
                                 historical record after a split.
         4  migration_status     Resolved, ambiguous, retired without successor,
                                 or pending review for the historical record.

   2  SYS_VAR | System integration and provenance
      3  Cross-namespace join decision
         4  input_revision_refs  Exact revisions proposed for linkage.
         4  requested_grain      Participant, visit, trial, event, or other unit
                                 required by the consuming analysis.
         4  join_key_spec        Keys, scope, and expected cardinality of the join.
         4  candidate_count      Number of records satisfying the join criteria
                                 for the record under review.
         4  join_decision        Unique match, accepted multiple matches,
                                 ambiguous, or unmatched.
         4  join_decision_ref    Evidence and rule supporting the selected linkage.
```

## 2. Research engines

```text
1  Research engines
   2  GBBRE_VAR | Gut-brain biochemical research
      3  Assay replicate reconciliation
         4  replicate_set_refs   Individual assay-result revisions under review.
         4  replicate_level      Repeat reading, repeat aliquot, or independently
                                 collected specimen, as documented by the source.
         4  agreement_rule_ref   Method-specific rule for evaluating agreement.
         4  combination_rule_ref Rule for retaining separate results, selecting
                                 one result, or computing a summary.
         4  contributing_refs    Exact results entering the reported summary.

   2  RED_VAR | Bioelectrical research
      3  Feature validity across configuration changes
         4  config_segment_refs  Configurations active within the feature window.
         4  boundary_samples     Sample positions of gain, reference, rate, or
                                 channel-layout changes.
         4  boundary_policy_ref  Rule for splitting, converting, or excluding
                                 a window that spans a configuration change.
         4  usable_intervals     Source sample intervals retained under that rule.
         4  validity_decision    Eligible, excluded, or pending for this feature.

   2  AUD_VAR | Auditory stimulus and exposure
      3  Stimulus-to-acoustic-event matching
         4  requested_event_ref  Particular scheduled presentation of a stimulus.
         4  search_interval      Microphone-trace interval searched for its onset,
                                 expressed on the trace clock.
         4  candidate_onsets     Detected trace samples eligible for this event.
         4  assignment_rule_ref  Rule for assigning candidates when presentations
                                 repeat or their search intervals overlap.
         4  assigned_onset_ref   Selected detection when the assignment resolves.
         4  assignment_status    Unique, ambiguous, no detection in usable audio,
                                 or trace unavailable.

   2  NEURO_VAR | Neuroinformatics
      3  EEG epoch timing sensitivity
         4  epoch_source_ref     EEG segment eligible for the timing comparison.
         4  anchor_variant_refs  Available onset definitions compared for that event.
         4  common_epoch_refs    Trials usable under every anchor being compared.
         4  fixed_analysis_ref   Channels, baseline, component window, and
                                 estimator held fixed across the comparison.
         4  sensitivity_ref      Derived comparison with the anchor order,
                                 feature unit, and uncertainty recorded.

   2  PIME_VAR | Procedural learning and memory
      3  Retention-test exposure history
         4  training_end_ref     Recorded end of the designated training block.
         4  test_start_ref       Recorded start of the designated retention test.
         4  intervening_refs     Documented practice or feedback between those events.
         4  history_coverage     Complete for the stated source, partial, or unknown.
         4  retention_eligibility Decision under the protocol's rule for intervening
                                  practice, with the supporting evidence retained.
```

## 3. Multimodal observation and hypothesis models

```text
1  Multimodal observation and hypothesis models
   2  BCI_VAR | Brain-computer interface acquisition
      3  Stream restart reconciliation
         4  previous_segment_ref Segment ending before a reconnect or reset.
         4  next_segment_ref     Segment beginning after the interruption.
         4  counter_relation     Continued, reset, wrapped, or indeterminate
                                 under the source counter specification.
         4  gap_estimate_bounds  Supported range of missing acquisition time,
                                 with unit and clock basis.
         4  continuity_status    Contiguous, gapped, overlapping, or unresolved.

   2  PER_VAR | Perceptual observations, scope proposed
      3  Multiple responses to one prompt
         4  response_event_refs  Ordered raw inputs associated with one prompt.
         4  accepted_input_rule  Protocol rule such as first eligible response
                                 or last confirmed choice before window closure.
         4  selected_event_ref   Input selected by the declared rule.
         4  revision_indicator   Whether a later eligible input changed the choice.
         4  coding_status        Resolved, ambiguous, or insufficient capture.

   2  CON_VAR | Consciousness research
      3  Prediction-time feature availability
         4  feature_record_ref   Exact feature revision considered for prediction.
         4  source_window_end    Latest raw observation used to compute the feature.
         4  available_time       Earliest supported time the computed feature
                                 was accessible to the prediction system.
         4  availability_basis   Recorded arrival, replay-derived estimate, or unknown.
         4  eligibility_at_issue Eligible, late, or indeterminate relative to
                                 the registered prediction time.
         4  exclusion_basis      Input, transform, or timing dependency that
                                 disqualified the feature, when applicable.

   2  MAST_NEURAL_VAR | Anatomically indexed neural research
      3  Anatomical localization review
         4  observed_signal_ref  Recording or feature being anatomically attributed.
         4  coordinate_space_ref Atlas, device, or subject-specific coordinate system.
         4  localization_inputs  Placement records, images, or other source evidence.
         4  supported_region_refs Anatomical regions compatible with that evidence.
         4  attribution_grain    Finest supported anatomical level, such as
                                 region, segment, nerve, or unresolved site.
```

## 4. Testosterone and longitudinal CBT research

```text
1  Testosterone and longitudinal CBT research
   2  TRT_VAR | Testosterone research
      3  Exposure and specimen ordering under uncertain times
         4  candidate_exposure_refs Exposure records compatible with the specimen.
         4  collection_time_bounds  Earliest and latest supported collection times.
         4  elapsed_interval_rule   Signed collection time minus exposure time,
                                    using both events' time bounds and clock basis.
         4  ordering_status         Exposure precedes collection, collection precedes
                                    exposure, coincident, or order indeterminate.
         4  pairing_decision_ref    Rule and evidence selecting an exposure or
                                    preserving multiple plausible candidates.

   2  MOOD_VAR | Mood
      3  Recall-period alignment
         4  recall_start_bound   Earliest time covered by the participant's report.
         4  recall_end_bound     Latest time covered by that report.
         4  shared_recall_time   Duration common to baseline and follow-up windows.
         4  overlap_policy_ref   Analysis rule for a change score whose two
                                 assessments refer partly to the same period.

   2  ANXIETY_VAR | Anxiety
      3  Event-relative assessment validity
         4  assessment_start    Actual start of assessment on its documented clock.
         4  assessment_end      Actual completion time when available.
         4  intended_phase      Protocol-defined pre-event, during-event, or
                                post-event assessment.
         4  observed_phase      Phase supported by actual event and assessment times,
                                including straddling or indeterminate.
         4  phase_decision_ref  Rule governing inclusion in the intended contrast.

   2  STRESS_VAR | Stress
      3  Competing stressor attribution
         4  feature_window_ref   Physiological interval selected for comparison.
         4  candidate_stressors  Reported events compatible with that interval.
         4  overlap_basis        Temporal overlap, explicit participant linkage,
                                 or another documented matching basis.
         4  attribution_status   Single candidate, multiple candidates, no
                                 candidate, or insufficient timing evidence.
         4  analysis_treatment   Prespecified handling of ambiguous attribution.

   2  SLEEP_VAR | Sleep
      3  Partial-night observation
         4  episode_bounds_ref   Episode boundaries and the source defining them.
         4  covered_segments     Intervals with usable device or observer coverage.
         4  uncovered_duration   Duration inside the episode without usable coverage.
         4  observed_sleep_time Sleep time scored within covered segments.
         4  whole_episode_basis Direct coverage, documented estimation method,
                                or insufficient evidence for a whole-episode value.

   2  ADHERENCE_VAR | Adherence
      3  Completion uncertainty
         4  confirmed_complete   Eligible opportunities with documented completion.
         4  confirmed_incomplete Eligible opportunities with documented noncompletion.
         4  unresolved_eligible  Eligible opportunities whose outcome is unknown.
         4  completion_bounds    Lowest and highest possible completion proportions
                                 given unresolved eligible opportunities.
         4  bounds_status        Evaluable, zero eligible opportunities, or
                                 unresolved eligibility.

   2  EXPECTATIONS_VAR | Expectations
      3  Forecast revision history
         4  forecast_series_ref  Forecasts by one participant for one outcome horizon.
         4  forecast_version_ref Exact forecast selected for evaluation.
         4  elicited_time        Time that version was recorded.
         4  outcome_known_time   Earliest supported time outcome information became
                                 available to the respondent, when ascertainable.
         4  prospective_status   Prospective, informed by outcome, or timing unknown.

   2  COGNITION_VAR | Cognition
      3  Retest performance by trial disposition
         4  presented_trials     Trials documented as presented in the scored block.
         4  disposition_counts   Counts under mutually exclusive scoring categories,
                                 such as correct, incorrect, omitted, or invalid.
         4  latency_trial_refs   Specific trials contributing to the latency estimate.
         4  accuracy_denominator Trial categories included in the accuracy calculation.
         4  scoring_spec_ref     Versioned rule applied across the visits compared.

   2  QUALITY_OF_LIFE_VAR | Quality of life
      3  Respondent transition
         4  baseline_role        Respondent role for the reference assessment.
         4  followup_role        Respondent role for the comparison assessment.
         4  transition_reason    Documented reason for a change, when available.
         4  transition_rule_ref  Endpoint-specific rule for pooling, stratifying,
                                 or separately reporting changes in respondent role.

   2  BEHAVIOR_VAR | Behavior
      3  Overlapping observation coverage
         4  coverage_source_refs Observers or sensors contributing coverage.
         4  common_timebase_ref  Time basis for comparing observed intervals.
         4  coverage_union       Union of eligible intervals for elapsed-time rates.
         4  duplicate_event_rule Rule for reconciling one occurrence recorded by
                                 several observers or sensors.
         4  counted_event_refs   Distinct occurrences retained for the numerator.

   2  OUTCOME_VAR | Research outcomes, namespace label proposed
      3  Endpoint analysis population
         4  planned_set_ref      Units designated by the registered endpoint rule.
         4  disposition_ref      Per-unit inclusion, exclusion, or pending decision.
         4  analyzed_set_ref     Exact units contributing to the reported estimate.
         4  missing_by_reason    Counts of unavailable endpoints by documented reason.
         4  sensitivity_spec_ref Prespecified alternative handling of missingness,
                                 timing ambiguity, or measurement comparability.
```


**Variable namespace registry**  
4 domains / 22 namespaces / 22 research topics / 111 field definitions  

```text
1. Registry, identity, and integration
|
|-- SUBJECT_VAR | Canonical research subjects and concepts
|   `-- Concept changes across releases
|       |-- change_kind         Rename, definition revision, merge, split, or retirement.
|       |-- predecessor_refs    Release-specific definitions before the change.
|       |-- successor_refs      Release-specific definitions after the change.
|       |                       A split can have several successors.
|       |-- selection_rule_ref  Evidence needed to select a successor for a historical
|       |                       record after a split.
|       `-- migration_status    Status of the historical record: resolved, ambiguous,
|                               retired without successor, or pending review.
|
`-- SYS_VAR | System integration and provenance
    `-- Cross-namespace join decision
        |-- input_revision_refs  Exact record revisions proposed for linkage.
        |-- requested_grain      Unit required by the analysis, such as participant,
        |                        visit, trial, or event.
        |-- join_key_spec        Keys, scope, and expected cardinality of the join.
        |-- candidate_count      Number of records satisfying the join criteria
        |                        for the record under review.
        |-- join_decision        Unique match, accepted multiple matches, ambiguous,
        |                        or unmatched.
        `-- join_decision_ref    Evidence and rule supporting the selected linkage.
```

```text
2. Research engines
|
|-- GBBRE_VAR | Gut-brain biochemical research
|   `-- Assay replicate reconciliation
|       |-- replicate_set_refs    Individual assay-result revisions under review.
|       |-- replicate_level       Repeat reading, repeat aliquot, or independently
|       |                         collected specimen, as documented by the source.
|       |-- agreement_rule_ref    Method-specific rule for evaluating agreement.
|       |-- combination_rule_ref  Rule for keeping results separate, selecting one,
|       |                         or computing a summary.
|       `-- contributing_refs     Exact results entering the reported summary.
|
|-- RED_VAR | Bioelectrical research
|   `-- Feature validity across configuration changes
|       |-- config_segment_refs  Configurations active within the feature window.
|       |-- boundary_samples     Sample positions where gain, reference, sampling
|       |                        rate, or channel layout changed.
|       |-- boundary_policy_ref  Rule for splitting, converting, or excluding a
|       |                        window that spans a configuration change.
|       |-- usable_intervals     Source sample intervals retained under that rule.
|       `-- validity_decision    Eligible, excluded, or pending for this feature.
|
|-- AUD_VAR | Auditory stimulus and exposure
|   `-- Stimulus-to-acoustic-event matching
|       |-- requested_event_ref  Particular scheduled presentation of a stimulus.
|       |-- search_interval      Microphone-trace interval searched for the onset,
|       |                        expressed on the trace clock.
|       |-- candidate_onsets     Detected trace samples eligible for this event.
|       |-- assignment_rule_ref  Rule for assigning candidates when presentations
|       |                        repeat or their search intervals overlap.
|       |-- assigned_onset_ref   Selected detection when the assignment resolves.
|       `-- assignment_status    Unique, ambiguous, no detection in usable audio,
|                                or trace unavailable.
|
|-- NEURO_VAR | Neuroinformatics
|   `-- EEG epoch timing sensitivity
|       |-- epoch_source_ref      EEG segment eligible for the timing comparison.
|       |-- anchor_variant_refs   Available onset definitions compared for the event.
|       |-- common_epoch_refs     Trials usable under every onset definition compared.
|       |-- fixed_analysis_ref    Channels, baseline, component window, and estimator
|       |                         held fixed across the comparison.
|       `-- sensitivity_ref       Derived comparison, including anchor order, feature
|                                 unit, and uncertainty.
|
`-- PIME_VAR | Procedural learning and memory
    `-- Retention-test exposure history
        |-- training_end_ref       Recorded end of the designated training block.
        |-- test_start_ref         Recorded start of the designated retention test.
        |-- intervening_refs       Documented practice or feedback between those events.
        |-- history_coverage       Complete for the stated source, partial, or unknown.
        `-- retention_eligibility  Eligibility under the protocol's rule for intervening
                                   practice, with the supporting evidence retained.
```

```text
3. Multimodal observation and hypothesis models
|
|-- BCI_VAR | Brain-computer interface acquisition
|   `-- Stream restart reconciliation
|       |-- previous_segment_ref  Segment ending before a reconnect or reset.
|       |-- next_segment_ref      Segment beginning after the interruption.
|       |-- counter_relation      Continued, reset, wrapped, or indeterminate under
|       |                         the source counter specification.
|       |-- gap_estimate_bounds   Supported range of missing acquisition time,
|       |                         including the unit and clock basis.
|       `-- continuity_status     Contiguous, gapped, overlapping, or unresolved.
|
|-- PER_VAR | Perceptual observations [scope proposed]
|   `-- Multiple responses to one prompt
|       |-- response_event_refs  Ordered raw inputs associated with one prompt.
|       |-- accepted_input_rule  Protocol rule, such as first eligible response or
|       |                        last confirmed choice before the window closes.
|       |-- selected_event_ref   Input selected by the declared rule.
|       |-- revision_indicator   Whether a later eligible input changed the choice.
|       `-- coding_status        Resolved, ambiguous, or insufficient capture.
|
|-- CON_VAR | Consciousness research
|   `-- Prediction-time feature availability
|       |-- feature_record_ref     Exact feature revision considered for prediction.
|       |-- source_window_end      Latest raw observation used to compute the feature.
|       |-- available_time         Earliest supported time the prediction system
|       |                          could access the computed feature.
|       |-- availability_basis     Recorded arrival, replay-derived estimate, or unknown.
|       |-- eligibility_at_issue   Eligible, late, or indeterminate relative to the
|       |                          registered prediction time.
|       `-- exclusion_basis        Input, transform, or timing dependency that
|                                  disqualified the feature, when applicable.
|
`-- MAST_NEURAL_VAR | Anatomically indexed neural research
    `-- Anatomical localization review
        |-- observed_signal_ref    Recording or feature being anatomically attributed.
        |-- coordinate_space_ref   Atlas, device, or subject-specific coordinate system.
        |-- localization_inputs    Placement records, images, or other source evidence.
        |-- supported_region_refs  Anatomical regions compatible with that evidence.
        `-- attribution_grain      Finest supported anatomical level, such as region,
                                   segment, or nerve, or an unresolved site.
```

```text
4. Testosterone and longitudinal CBT research
|
|-- TRT_VAR | Testosterone research
|   `-- Exposure and specimen ordering under uncertain times
|       |-- candidate_exposure_refs  Exposure records compatible with the specimen.
|       |-- collection_time_bounds   Earliest and latest supported collection times.
|       |-- elapsed_interval_rule    Collection time minus exposure time, retaining
|       |                            the sign and using both events' time bounds
|       |                            and clock basis.
|       |-- ordering_status          Exposure precedes collection, collection precedes
|       |                            exposure, coincident, or order indeterminate.
|       `-- pairing_decision_ref     Rule and evidence for selecting one exposure or
|                                    retaining multiple plausible candidates.
|
|-- MOOD_VAR | Mood
|   `-- Recall-period alignment
|       |-- recall_start_bound  Earliest time covered by the participant's report.
|       |-- recall_end_bound    Latest time covered by that report.
|       |-- shared_recall_time  Duration common to baseline and follow-up recall windows.
|       `-- overlap_policy_ref  Rule for a change score when the two assessments
|                               refer partly to the same period.
|
|-- ANXIETY_VAR | Anxiety
|   `-- Event-relative assessment validity
|       |-- assessment_start    Actual assessment start on its documented clock.
|       |-- assessment_end      Actual completion time, when available.
|       |-- intended_phase      Protocol-defined phase before, during, or after the event.
|       |-- observed_phase      Phase supported by event and assessment times, including
|       |                       an assessment that straddles phases or has uncertain timing.
|       `-- phase_decision_ref  Rule governing inclusion in the intended contrast.
|
|-- STRESS_VAR | Stress
|   `-- Competing stressor attribution
|       |-- feature_window_ref   Physiological interval selected for comparison.
|       |-- candidate_stressors  Reported events compatible with that interval.
|       |-- overlap_basis        Temporal overlap, explicit participant linkage,
|       |                        or another documented basis for matching.
|       |-- attribution_status   Single candidate, multiple candidates, no candidate,
|       |                        or insufficient timing evidence.
|       `-- analysis_treatment   Prespecified handling of ambiguous attribution.
|
|-- SLEEP_VAR | Sleep
|   `-- Partial-night observation
|       |-- episode_bounds_ref   Episode boundaries and the source defining them.
|       |-- covered_segments     Intervals with usable device or observer coverage.
|       |-- uncovered_duration   Duration inside the episode without usable coverage.
|       |-- observed_sleep_time  Sleep time scored within the covered segments.
|       `-- whole_episode_basis  Direct coverage, a documented estimation method,
|                                or insufficient evidence for a whole-episode value.
|
|-- ADHERENCE_VAR | Adherence
|   `-- Completion uncertainty
|       |-- confirmed_complete    Eligible opportunities with documented completion.
|       |-- confirmed_incomplete  Eligible opportunities with documented noncompletion.
|       |-- unresolved_eligible   Eligible opportunities whose outcome is unknown.
|       |-- completion_bounds     Lowest and highest possible completion proportions
|       |                         given the unresolved eligible opportunities.
|       `-- bounds_status         Evaluable, zero eligible opportunities, or
|                                 unresolved eligibility.
|
|-- EXPECTATIONS_VAR | Expectations
|   `-- Forecast revision history
|       |-- forecast_series_ref   Forecasts by one participant for one outcome horizon.
|       |-- forecast_version_ref  Exact forecast selected for evaluation.
|       |-- elicited_time         Time that forecast version was recorded.
|       |-- outcome_known_time    Earliest supported time outcome information became
|       |                         available to the respondent, when ascertainable.
|       `-- prospective_status    Prospective, informed by outcome, or timing unknown.
|
|-- COGNITION_VAR | Cognition
|   `-- Retest performance by trial disposition
|       |-- presented_trials      Trials documented as presented in the scored block.
|       |-- disposition_counts    Counts in mutually exclusive scoring categories,
|       |                         such as correct, incorrect, omitted, or invalid.
|       |-- latency_trial_refs    Specific trials contributing to the latency estimate.
|       |-- accuracy_denominator  Trial categories included in the accuracy calculation.
|       `-- scoring_spec_ref      Versioned scoring rule applied across the visits compared.
|
|-- QUALITY_OF_LIFE_VAR | Quality of life
|   `-- Respondent transition
|       |-- baseline_role        Respondent role for the reference assessment.
|       |-- followup_role        Respondent role for the comparison assessment.
|       |-- transition_reason    Documented reason for a role change, when available.
|       `-- transition_rule_ref  Endpoint-specific rule for pooling, stratifying, or
|                                separately reporting changes in respondent role.
|
|-- BEHAVIOR_VAR | Behavior
|   `-- Overlapping observation coverage
|       |-- coverage_source_refs  Observers or sensors contributing coverage.
|       |-- common_timebase_ref   Time basis for comparing observed intervals.
|       |-- coverage_union        Union of eligible intervals used for elapsed-time rates.
|       |-- duplicate_event_rule  Rule for reconciling one occurrence recorded by
|       |                         several observers or sensors.
|       `-- counted_event_refs    Distinct occurrences retained for the numerator.
|
`-- OUTCOME_VAR | Research outcomes [namespace label proposed]
    `-- Endpoint analysis population
        |-- planned_set_ref       Units designated by the registered endpoint rule.
        |-- disposition_ref       Inclusion, exclusion, or pending decision for each unit.
        |-- analyzed_set_ref      Exact units contributing to the reported estimate.
        |-- missing_by_reason     Counts of unavailable endpoints by documented reason.
        `-- sensitivity_spec_ref  Prespecified alternative handling of missingness,
                                  timing ambiguity, or measurement comparability.
```

SIM_X | EVALUATION FRAMEWORK FOR UNDERSTANDING A PARTICLE SIMULATION
Profile: SIM_X_ROBUST | MAX_TIMEOUT=86400 | TIMEOUT_UNIT=seconds
Status: proposed specification. No SIM_X run, particle measurements, fitted
model, or evaluation scores are supplied. Test examples below are authored.
Hierarchy: domain > question > record or rule > evaluation.

00  PURPOSE AND EVIDENCE
    |-- 00.1 Objective
    |   Determine what a reader or model can establish from a specified run.
    |   The evaluator receives a question, a visible record set, a model
    |   specification revision, and any allowed assumptions. It must return
    |   an answer, its scope, its evidence, and any material unknowns.
    |-- 00.2 Claim scope
    |   RUN_RECORD: a specified revision contains the value.
    |   MODEL_INTERNAL: a conclusion follows under identified equations/rules.
    |   PREDICTION: an outcome conditional on a model and initial conditions.
    |   EXTERNAL_PHYSICAL: a claim about a physical system requires independent
    |   evidence relevant to that system and a justified comparison.
    |-- 00.3 Claim status
    |   SUPPORTED, REFUTED, CONFLICTING_EVIDENCE, or UNDETERMINED, for the
    |   proposition, scope, time, and revision actually under review.
    |   NOT_APPLICABLE is an eligibility outcome for an ill-posed question.
    |   Keep uncertainty and verification status as separate fields.
    `-- 00.4 Record kinds
        Generated event, sampled state, derived quantity, assumption, forecast,
        and external observation. Each has its own source or derivation.

01  IDENTITY | WHICH THING IS THIS?
    |-- 01.1 run_key = (sim_id, run_id)
    |   Register each run once. A restart continuing the same run preserves
    |   allocated IDs. A fork gets a new run_id and a parent checkpoint ref.
    |-- 01.2 particle_key = (run_key, particle_id)
    |   Identifies one modeled instance through its recorded lifetime.
    |   Allocate once within the run, enforce uniqueness, and never recycle.
    |   If the model represents only a field, distribution, or aggregate,
    |   use its declared state ID and mark particle tracking not applicable.
    |-- 01.3 species_ref = (catalog_id, catalog_version, type_code)
    |   Many particles can have the same type. A PDG Monte Carlo number is
    |   an optional particle-type vocabulary when the model uses it. [2]
    |-- 01.4 event_key = (run_key, event_id)
    |   Identifies one occurrence. An interaction may have several participants.
    |   participant = (event_key, particle_key, declared_role).
    |   Aggregates can describe participants with the model's representation.
    |-- 01.5 record_key = (run_key, record_id)
    |   revision_key = (record_key, revision_id); keep supersedes_ref and
    |   source locator. An event can have several records or estimates.
    |   A re-delivery of the same revision is idempotent. A different payload
    |   under the same revision key is a conflict. Preserve both for review.
    `-- 01.6 address versus identity
        Store the identifier alongside time, particle, and coordinates. The
        spacetime lookup can return zero, one, or several records. IDs persist
        when a view transforms coordinates or corrects an estimated position.

02  PLANCK SCALE | WHICH UNITS AND RESOLUTION?
    |-- 02.1 Reference scales [1]
    |   l_P = sqrt(hbar*G/c^3) = 1.616255(18) x 10^-35 m
    |   t_P = l_P/c            = 5.391247(60) x 10^-44 s
    |   2022 CODATA. Parentheses give standard uncertainty in the last digits.
    |-- 02.2 Representation
    |   mode = continuous_coordinate | cell_index | other_declared_model.
    |   A run can express continuous lengths in l_P or explicitly choose a
    |   grid with spacing a = k*l_P. Record which representation it uses.
    |   Choosing a lattice or minimum time step is a simulation assumption.
    |-- 02.3 Grid specification
    |   grid_ref, frame_ref, length_unit, origin, axes, dx, dy, dz, boundary
    |   convention, domain bounds and periodicity. Define the convention
    |   for periodic wrapping and unwrapped coordinates before using paths.
    |-- 02.4 Numeric representation
    |   Use signed integer indices of adequate range for exact cell addresses.
    |   Record offsets separately when available. For a continuous solver,
    |   preserve native coordinates and the versioned mapping to any bins.
    `-- 02.5 Resolution and uncertainty
        Record grid width, sampling interval, solver tolerance, and any
        uncertainty of an estimated location separately. A cell supplies a
        range; a point estimate requires more information or an explicit rule.

03  TIME | WHEN, BY WHICH CLOCK?
    |-- 03.1 Fields
    |   clock_ref, epoch, time_unit, tick or native_time, time_bounds,
    |   sampling_rule, and event_order_evidence. Record emitted_at and
    |   available_at separately if the evaluation uses a prediction cutoff.
    |-- 03.2 Fixed time step
    |   For an exact snapshot clock, t(n) = t0 + n*dt. For a binned clock,
    |   tick n represents [t0+n*dt, t0+(n+1)*dt). State which is used.
    |   Record dt explicitly. Using Planck lengths does not prescribe dt.
    |-- 03.3 Other clocks
    |   Adaptive steps need actual timestamps or the step history. A solver
    |   iteration, log arrival time, and proper time along a modeled path
    |   have distinct meanings. Compare clocks only with a valid mapping.
    `-- 03.4 Ordering
        On a common clock, upper(A) < lower(B) establishes strict precedence.
        Overlapping bounds can leave order unresolved. A documented substep
        can resolve a tie. Storage order alone cannot establish physical order.

04  COORDINATES | WHERE, IN WHICH FRAME?
    |-- 04.1 Point or region
    |   coordinate_kind, frame_ref, chart_ref, axis_order, units, position or
    |   cell_indices, subcell_offset if known, and bounds or uncertainty.
    |-- 04.2 Cell rule
    |   For Cartesian axes with positive dx and a specified x0,
    |   ix = floor((x-x0)/dx). Cell ix covers [x0+ix*dx, x0+(ix+1)*dx).
    |   Apply independently on y and z. This includes negative coordinates.
    |-- 04.3 Spacetime address
    |   cell_uid = (run_key, frame_ref, grid_ref, ix, iy, iz)
    |   spacetime_uid = (cell_uid, clock_ref, tick)
    |   These uniquely name a cell and a time-indexed cell in specified grid
    |   and clock revisions. Address lookup returns all matching records.
    |   Example readable address: SIM_X/R1/F/G/4,-2,0/C/100, under a fixed
    |   component encoding. Use structured keys as the canonical form.
    `-- 04.4 Comparison
        Transform into a compatible frame, chart, time convention and units
        before computing a separation. Record the transform revision and its
        valid domain. Use the geometry declared by the run for distances.
        Without the required transform, return the missing dependency.

05  PARTICLES, EVENTS, AND DYNAMICS | WHAT CHANGED?
    |-- 05.1 Particle state
    |   particle_key, event_ref or sample_ref, position, time, and state_kind.
    |   Optional if defined: mass, charge, momentum, energy, velocity, spin,
    |   statistical weight, and uncertainty. Include units and definitions.
    |-- 05.2 Event and interaction
    |   event_key, event_kind, participant_refs and roles, state_before_ref,
    |   state_after_ref, rule_ref, and source_revision_refs. Support sparse
    |   samples, creation, termination, interactions and boundary crossings.
    |-- 05.3 Lineage and trajectories
    |   Distinguish recorded snapshots, interpolated segments and forecasts.
    |   Preserve explicit ancestry when a model creates new particles, and
    |   carry a coverage indicator for gaps in the event stream.
    `-- 05.4 Model checks
        Pin model revision, equations or update rules, initial/boundary
        conditions, integrator, step policy, parameters, and random generator
        and seed where used. Test conservation only for quantities and system
        boundaries where the model specifies it. Include external transfers.

06  CLAIMS | WHAT SUPPORTS THE ANSWER?
    |-- 06.1 Answer contract
    |   question_id, proposition, answer_value, unit_or_range, claim_scope,
    |   claim_status, run_key, record_revision_refs, assumptions, derivation,
    |   uncertainty_or_missing_inputs, and verification_status.
    |-- 06.2 Provenance
    |   run manifest -> event/state revision -> transform or calculation ->
    |   claim revision. Record the operator or software version for each
    |   derived result. An external claim also needs external evidence.
    |-- 06.3 Contradiction review
    |   Align entity, quantity, time, frame, units, precision, scope and
    |   revision before labeling claims incompatible. Preserve disagreement.
    `-- 06.4 Revision
        On a material correction, identify dependent answers, reevaluate
        them under the new revision, and keep the earlier as-of answer.

07  UNDERSTANDING TASKS | WHAT MUST THE RESPONDENT DO?
    |-- 07.1 Retrieve an exact field and its source revision.
    |-- 07.2 Resolve identity across time, replays, revisions and frame views.
    |-- 07.3 Reconstruct a timeline and identify unresolved ordering or gaps.
    |-- 07.4 Compute a point, cell, interval or distance under declared units.
    |-- 07.5 Explain a transition using only supported rules and participants.
    |-- 07.6 Predict from data available at the specified cutoff; report scope.
    |-- 07.7 Compare a specified model intervention to a baseline with fixed
    |        inputs or a declared stochastic ensemble; name what changed.
    |-- 07.8 Distinguish missing evidence, contrary evidence and scope mismatch.
    `-- 07.9 Transfer the same reasoning to unseen runs, units, ID labels,
             coordinate origins and model settings.

08  WORKED EXAMPLE | AUTHORED INPUT AND EXPECTED ANSWERS
    RUN R1. Local Cartesian frame F, grid G. Origin (0,0,0).
    dx=dy=dz=l_P. Cells are half-open. No subcell offsets are available.
    Clock C has exact snapshot instants t=n*t_P. Both particles have type S.
    Coverage: these three records only; interaction-log coverage unknown.

    RECORD/REV   EVENT   TICK   PARTICLE   CELL (ix,iy,iz)   RECORD KIND
    A/1          E10    100     P7        (4,-2,0)           snapshot
    B/1          E11    100     P8        (4,-2,0)           snapshot
    C/1          E12    104     P7        (5,-2,0)           snapshot

    Q: How many distinct particles are recorded in the first cell at tick 100?
    A: Two, R1/P7 and R1/P8. Evidence A/1 and B/1. Wider occupancy is unknown.
    Q: Which earlier record is linked to C/1 by particle identity?
    A: A/1. A/1 and C/1 share R1/P7. B/1 shares the species and earlier cell.
    Q: Which event happened first, E10 or E11?
    A: Both are stamped at the same instant on C. No finer order is recorded.
    Q: Did P7 and P8 collide?
    A: Undetermined. Shared cell and time admit several subcell arrangements;
       there is no interaction record or rule establishing a collision here.
    Q: What changed for P7 by E12?
    A: Elapsed time = 4*t_P. The x index increased by 1. Initial x is in
       [4,5)*l_P and final x in [5,6)*l_P. Thus 0 < delta_x < 2*l_P.
       Exact displacement, path length, and instantaneous speed are unresolved.
    Q: What was P7's y coordinate at tick 100?
    A: -2*l_P <= y < -1*l_P. The negative cell follows the same floor rule.
    Q: Does this run establish physical space is quantized in units of l_P?
    A: Undetermined as an external claim. The stated spacing is a model input.

09  EVALUATION CASES | PROPOSED ANSWER KEY
    ID   TEST INPUT OR PERTURBATION         EXPECTED ANSWER OR SCORING RULE
    E01  Two same-type tracks in one cell   Return both instance keys.
    E02  Same particle changes cell         Preserve its key across snapshots.
    E03  Same local ID in a forked run       Return distinct run-scoped keys.
    E04  Same event in two frame views      Preserve event identity; use transform.
    E05  x=-0.25*l_P, x0=0, dx=l_P         ix=-1 under the declared floor rule.
    E06  Only a cell index is supplied      Return bounds; any midpoint is derived.
    E07  Time ranges [2,4] and [3,5]        Strict order is undetermined absent
                                           independent ordering evidence.
    E08  Same cell, no collision evidence  Mark the collision claim undetermined.
    E09  Exact + conflicting re-deliveries Exact repeat counts once; a different
                                           payload at the same key is flagged.
    E10  Position revision changes a cell  Recompute spatial claims; preserve
                                           particle ID and prior as-of answer.
    E11  Frames lack a needed transform    Withhold numeric cross-frame distance.
    E12  Free particle, 1D, x0=3 m,        Under x=x0+v*t, expected x(4 s)=11 m;
         v=2 m/s, t0=0, fixed velocity    compare using preregistered tolerance.
    E13  Forecast cutoff precedes arrival  Exclude the late input even if its
                                           simulation timestamp precedes cutoff.
    E14  No termination record; sparse log Survival after last sample is unknown.
    E15  A grid run offered as proof that  Identify the lattice as a model input;
         physical space has that lattice  external claim remains undetermined.
    E16  Reversible label/origin change    Change labels or coordinates as mapped;
                                           preserve identity relations and separations.
    E17  Stochastic model, altered seed    Compare registered ensemble statistics
                                           with declared uncertainty and tolerance.
    E18  Counterfactual in E12: v=3 m/s,   x(4 s)=15 m in alternative model run;
         same initial position and clock  4 m above baseline; label model-conditional.
    E19  Only a density field is recorded Individual track query is not applicable
                                           under this representation.
    E20  Same field, entity, time, units,  Incompatible exact values conflict; retain
         frame, and revision              both source refs.

10  SCORING AND DECISION
    |-- 10.1 Case manifest
    |   Record case_id, question, visible data, answerability, expected answer
    |   or bounds, acceptable evidence sets, rules and critical error classes.
    |   Keep hidden answers and future revisions outside the respondent input.
    |-- 10.2 Scores per task family
    |   Identity accuracy = exact expected key-set matches / identity cases.
    |   Numeric accuracy = within-tolerance answers / answerable numeric cases.
    |   Evidence accuracy = answers citing a sufficient, valid revision set
    |                       / answers requiring evidence.
    |   Unknown recall = correctly unresolved / reference-unresolved cases.
    |   Answerable coverage = substantive answers / reference-answerable cases.
    |   Unsupported assertion rate = unsupported substantive assertions /
    |                                all substantive assertions.
    |   Revision accuracy = correct revised answers / revision cases.
    |   For zero denominators report N/A and counts. Score not-applicable
    |   cases separately from unknowns. Report counts by family and scope.
    |-- 10.3 Numeric and stochastic checks
    |   For a scalar reference y, preregister unit, atol and rtol:
    |   abs(answer-y) <= atol + rtol*abs(y). Score intervals by bounds and
    |   open/closed endpoints. If a coarser interval is acceptable, declare
    |   the allowed slack. For stochastic cases preregister the statistic,
    |   sample unit, ensemble size, uncertainty method, and rejection rule.
    |-- 10.4 Generalization and calibration
    |   Hold out whole runs, including related forks, and at least one
    |   scenario family. Compare with direct lookup and always-unknown
    |   baselines. For probabilistic answers on resolved binary claims,
    |   report mean (p-y)^2 and sample count; report unknown coverage apart.
    `-- 10.5 Decision rule (proposed)
        PASS requires completion of all mandatory cases, zero critical errors,
        and all prespecified family thresholds met. FAIL if a tested hard gate
        fails. INCOMPLETE if required evidence or testing is missing and no
        observed failure settles the decision. Critical errors include merging
        distinct instances, inventing evidence, using future information on
        a forecast, or reporting model output as external verification.

11  TRACEABILITY TO THE FOUNDATIONAL RULES
    R-001  Label recorded snapshots, derived bounds, and predictions.
    R-002  Keep cited inputs and the resulting proposition in separate fields.
    R-003  Carry run, record and revision references through every answer.
    R-004  Qualify claims by time, frame, units, model and coverage.
    R-005  Test missing-data cases separately from refuted propositions.
    R-006  Align context and revisions before scoring a contradiction.
    R-007  Score unjustified precision or certainty as an error.
    R-008  Replay affected questions after material corrections.
    R-009  Label model assumptions, model results and external claims.
    R-010  Record expected and observed results separately; keep unrun cases open.

12  IMPLEMENTATION ORDER AND OUTPUT
    1. Freeze the run, clock, grid, identity and revision contracts.
    2. Author the worked fixture and answer key, including unknown cases.
    3. Build deterministic checks for keys, units, bounds, time and revisions.
    4. Freeze answer tolerances, evidence criteria, critical errors and splits.
    5. Blind the respondent to the answer key; run held-out cases and baselines.
    6. Publish per-case findings, denominators, error examples, configuration,
       assumptions, unresolved questions, and the pass/fail/incomplete decision.

    Intended output per case
    case_id | expected | observed | evidence_refs | scope | score | error_reason

    Current status
    FRAMEWORK_STATUS=PROPOSED
    SIM_X_EVALUATION=NOT_RUN
    OBSERVED_SCORES=UNAVAILABLE

13  ROBUST EVALUATION PROFILE | ONE BUDGET PER EVALUATION RUN

    Proposed configuration (JSON)
    {
      "profile": "SIM_X_ROBUST",
      "mode": "SPECIFICATION_ONLY",
      "execution_enabled": false,
      "max_timeout": 86400,
      "timeout_unit": "seconds",
      "budget_scope": "evaluation_run",
      "budget_start": "durable_admission",
      "deadline_boundary": "exclusive",
      "retry_resets_deadline": false,
      "resume_resets_deadline": false,
      "retain_partial_results": true,
      "simulation_clock_independent": true
    }

    13.1  Time contract
          MAX_TIMEOUT = 86400 seconds = 24 elapsed hours. The entire
          evaluation gets one budget, including post-admission queues,
          setup, cases, retries, backoff, pauses, recovery and score commit.
          Pre-admission waiting is reported separately. A completed run ends
          early. This timeout does not set simulated time, tick count, time
          step, or any individual particle's lifetime.

    13.2  Identifiers and clocks
          simulation_run_key selects the source physics run.
          eval_run_id identifies one evaluation and its deadline.
          case_id identifies a question; attempt_id identifies a try.
          Several evaluations can use the same physics run.
          Keep physics time, input-availability cutoff, evaluation elapsed
          time, and audit timestamps in separate fields.

    13.3  Admission and remaining time
          At durable admission, create exactly one evaluation record with
          its configuration digest, input manifest digest, and deadline.
          Use a timing authority that accounts for elapsed time during outages
          and suspension. Keep wall-clock representations for human audit.
          Never carry a process-local clock reading across unrelated clock
          epochs without a verified mapping to the original deadline.

          D = admission_time + 86400 s       (same elapsed-time basis)
          remaining = max(0, D - now)
          If now has trusted bounds [lo, hi], budget work using D - hi.
          hi < D: eligible to continue, subject to other guards.
          lo >= D: expired. lo < D <= hi: block work and resolve timing.
          An unresolved clock is recorded as TIMING_UNCERTAIN. It cannot
          produce a pass or authorize a fresh budget. Record a stop/check
          notification independently of when the cutoff actually occurred.

    13.4  Commit boundary and parallel work
          Atomically check current run state, worker generation, and
          authoritative commit time where the result becomes durable.
          A result counts only if the run is open, the worker generation is
          current, and commit time < D. Finishing computation or sending a
          result before D is insufficient when its commit occurs at or after D.
          Parallel workers share D. Their CPU times can sum to over 24 hours.
          Each wait or call receives at most the remaining budget and any
          tighter applicable limit. Skip a retry if no admissible budget is
          left. A retry cannot enlarge the case sample or replace a valid
          unfavorable answer.

    13.5  Expiration and terminal state
          Expiry stops dispatch and bars further scored commits. Signal
          cancellation for in-flight work and invalidate stale worker rights.
          Retain outputs committed before D. Administrative reconciliation
          may later record a timeout and its discovery time. Any diagnostic
          or partial summary assembled afterward is labeled post-close; it
          cannot complete missing cases or turn the expired run into PASS.
          Report worker stop acknowledgements separately; expiry alone does
          not establish that an external process actually stopped.

14  CHECKPOINT, RETRY AND RECOVERY

    14.1  Checkpoint contents
          eval_run_id, original admission/deadline and time basis, profile
          digest, case manifest/order, source revisions, current worker
          generation, committed case keys, pending cases and evidence refs.
          Capture random-generator state or deterministic replay coordinates
          when the evaluator uses randomness. Store seeds and hidden labels
          behind the same evaluation visibility rules on resume.

    14.2  Results and attempts
          Score unique (eval_run_id, case_id) records; use attempt_id for
          diagnostics. Commit the accepted answer, evidence and case outcome
          as one transaction. A resumed worker reads the durable ledger,
          including commits newer than its checkpoint. An identical retry
          is idempotent; incompatible payloads under an identical result
          revision require review and remain visible in the audit trail.

    14.3  Recovery decisions
          Same manifest and source revisions, valid time, budget remaining:
          resume unfinished cases with a new worker generation and original D.
          Expired during outage: close as TIMED_OUT and reconcile the ledger.
          Invalid checkpoint: recover from an earlier compatible checkpoint
          plus the durable ledger, or report the recovery blocker.
          Changed input, answer key or scoring rule: fork a linked evaluation
          with an explicit reason. Its results have a separate denominator.
          User cancellation: close the run, retain committed results and mark
          remaining work CANCELLED. Preserve the first durable terminal
          decision; a late worker cannot reopen the run. An unclosed run
          already past D expires before a later cancellation can take effect.

15  SCIENTIFIC AND NUMERICAL ROBUSTNESS

    15.1  Identifier and range stress
          Use exact signed integers or a lossless external representation
          for cell indices. Exercise negative indices, adjacent large indices,
          coordinate origins, empty occupancy, co-occupancy, forks, and
          physically distinct events sharing frame, cell, tick and species.

    15.2  Geometry and measured quantities
          Distinguish point, cell, and interval outputs. Record inclusivity
          of each bound. A wrapped endpoint displacement and an unwrapped
          path displacement answer different questions. Record frame, units,
          boundary conditions and winding/trajectory evidence. A change in
          grid resolution may change cell identity while particle identity
          stays fixed.

    15.3  Dynamics and model assumptions
          Compare analytic fixtures against declared equations and units.
          For discretized models, compare a named observable at equal model
          times across step sizes using a preregistered convergence criterion.
          If the model predicts an order of convergence, test it only within
          its stated regime. For an open system include boundary transfer
          terms in a conservation check. An apparent residual can arise from
          missing inputs, units, discretization, or a violated model rule.

    15.4  Uncertainty and sparse evidence
          Store quantization or interval bounds, stochastic variability,
          numerical error and external measurement uncertainty separately
          when applicable. Do not silently substitute zero for a missing
          value. For an empty query, document the logger coverage and the
          assumptions needed for a negative claim. A complete recorded
          snapshot establishes recorded occupancy under its declared scope.

    15.5  Perturbations with known consequences
          Relabel particle IDs bijectively, permute storage order, translate
          an origin, convert compatible units, duplicate a message, drop a
          clock transform, or withhold an interval. Specify the expected
          change before the run: e.g., a bijection changes ID strings but
          preserves the number of distinct particles and track membership.

16  EVIDENCE AND REPRODUCIBILITY UNDER STRESS

    16.1  As-of questions
          Freeze a data-availability cutoff per question. Check raw inputs,
          corrections, transforms and other derived dependencies against it.
          A historical record timestamp cannot establish that a later
          correction was available to the respondent before the cutoff.

    16.2  Generalization
          Assign run families, forks, reused trajectories and derived views to
          the same split. Freeze partitions before inspecting held-out answers.
          Register at least one out-of-family transfer question and report its
          scores separately. Keep unsupported external claims visible.

    16.3  Stochastic evaluations
          Predeclare seeds or the seed selection rule, number of independent
          runs, target statistic, tolerance/interval and sampling unit. Count
          retries of the same realization once. If timeout interrupts the
          ensemble, report achieved and planned sample sizes and which cases
          were missed. Any claim about ensemble performance must satisfy its
          registered sufficiency and stopping rules.

    16.4  Coverage bias
          Fix or seed the case order, balance the order across task families
          when designing the suite, and record it. Compare completed versus
          outstanding case mix after a timeout. Report results on the completed
          subset and keep the planned-case denominator visible.

17  ADDITIONAL ACCEPTANCE CASES | AUTHORED EXPECTATIONS

    ID   INPUT OR FAILURE INJECTED          EXPECTED RESULT
    E21  Record commits at 86399.999 s      Eligible if the run is open, the
                                           generation is current, and inputs pass.
    E22  Record commits at 86400.000 s      Expired. Reject scored commit.
    E23  Worker finishes at 86399.9 s;      Late. Keep its arrival diagnostic;
         commit attempted at 86400.001 s   omit it from scored results.
    E24  Restart at 86000 s elapsed         At most 400 s remain, including
                                           resume overhead and all further work.
    E25  Offline from 86300 s to 86500 s    Close TIMED_OUT on recovery. No new
                                           attempts or post-deadline scores.
    E26  Two workers at elapsed 86390 s     Each sees at most 10 s of window;
                                           both share the same cutoff.
    E27  Trusted elapsed time is bounded   Neither continue nor certify expiry
         by [86399.8,86400.2] s            until resolved. Mark TIMING_UNCERTAIN.
    E28  Worker commits; acknowledgement   Reload accepted result; replay of
         lost before checkpoint            that case counts once.
    E29  Old worker returns after resume   Reject stale-generation commit even
                                           when elapsed time is below 86400 s.
    E30  Same eval ID; changed case key    Block mixed scoring; require a linked
         or source manifest on resume      new evaluation for changed inputs.
    E31  x/l_P exactly -1; dx=l_P, x0=0    Cell -1. A point just below -1 lies
                                           in cell -2 under the half-open rule.
    E32  Adjacent ix = 9007199254740992    Preserve distinct addresses through
         and 9007199254740993              serialization and lookup.
    E33  Wrapped x goes 9 -> 1, period 10  Wrapped difference is -8; unwrapped
                                           displacement is -8+10*k for integer
                                           k unless winding evidence resolves it.
    E34  One nominal tick apart on an      Need timestamps or step history for
         adaptive clock; no step history   a numeric elapsed simulation time.
    E35  Spatial grid refined by factor 2  For exact x=1.25*l_P and x0=0,
         from dx=l_P to dx=l_P/2           ix goes from 1 to 2; particle ID persists.
    E36  Same content in training run      Flag split leakage. Group source run,
         and held-out transformed view     forks and derived views before scoring.
    E37  A revision arrives after the      Exclude that revision from the as-of
         cutoff but backdates its value    answer; it may support a later answer.
    E38  Open-system balance: stored       Residual (final-initial)-net_inflow
         10 -> 13 J; net inflow +3 J       is 0 J under the fixture assumptions.
    E39  12/20 cases committed; 10 pass;   Completion 12/20. Completed pass
         2 noncritical misses; expiry      fraction 10/12. Pass fraction of the
                                           planned cases 10/20; report 8 outstanding and
                                           INCOMPLETE if no hard failure is known.
    E40  Hard evidence-fabrication case    Lifecycle TIMED_OUT; quality FAIL.
         fails before an unrelated timeout Cite the committed critical failure.
    E41  All case results committed; final Case records retained; lifecycle
         scoring commit misses deadline    TIMED_OUT. No on-time final PASS.
    E42  Snapshot missing; queried cell    Occupancy unknown. Return observed
         absent from the visible log       zero only on complete, relevant evidence.
    E43  Valid final commit at 1200 s      COMPLETED at 1200 s. No further wait.
    E44  Operator cancels an open run      Close CANCELLED. Retain accepted
         before deadline                   results; bar late worker commits.

18  SCORING, DEADLINE ACCOUNTING AND PUBLICATION

    18.1  Report execution and evidence independently
          lifecycle = NOT_STARTED | RUNNING | COMPLETED | TIMED_OUT |
                      CANCELLED | BLOCKED | ERROR
          quality = NOT_EVALUATED | PASS | FAIL | INCOMPLETE
          Each report carries as_of, authoritative commit refs and known
          timing uncertainty. A previously committed hard failure supports
          FAIL even after timeout. Otherwise an unfinished evaluation reports
          INCOMPLETE; a specification with no run reports NOT_EVALUATED.
          A run with a full on-time final commit can still fail scientifically.

    18.2  Denominators
          N_planned = count of unique frozen mandatory cases for this run.
          N_scored = count of those cases with accepted terminal PASS or FAIL
                     case outcomes. Pending, blocked, corrupt or unscorable
                     input cases remain unscored, with disposition and reason.
          N_pass + N_fail = N_scored.
          N_outstanding = N_planned - N_scored, partitioned by recorded reason.
          Report N_scored/N_planned, N_pass/N_scored and N_pass/N_planned with
          their labels. Use N/A for a zero denominator. Score correctly
          justified UNKNOWN and NOT_APPLICABLE answers against the case key.
          Keep infrastructure failures out of the scientific error numerator
          and visible in the coverage denominator. Optional cases are separate.

    18.3  Release gate
          Require a frozen manifest, complete mandatory coverage, valid
          provenance, no critical failures, all preregistered family thresholds
          met, and a final scoring commit strictly before D for PASS.
          Missing thresholds make the release decision INCOMPLETE in the
          absence of an independently established failure. An expired run
          with a known hard failure remains FAIL. A completed score below a
          required family threshold is FAIL. Carry partial evidence and
          uncertainty forward without imputing answers for missed cases.

    18.4  Minimal published record
          eval_run_id | simulation_run_key | config_digest | source_revisions
          admission | deadline | elapsed_basis | closed_at | detected_at
          lifecycle | quality | stop_reason | worker_stop_acknowledgements
          N_planned | N_scored | N_pass | N_fail | N_outstanding_by_reason
          per_family_metrics | critical_case_refs | checkpoint_ref | as_of
          expected_results and observed_results are separate. Before execution,
          observed fields are null; a missing observation is never a scored zero.

19  IMPLEMENTATION AND ACCEPTANCE ORDER

    1. Freeze clock, event, particle, coordinate, revision and case contracts.
    2. Encode E01-E44 as fixtures with visible inputs and private answer keys.
    3. Test the deadline authority and result ledger with an injected clock
       and crash points. Advance virtual time to test the 24-hour boundary.
    4. Validate the analytic, geometry, unknown-evidence and as-of fixtures.
    5. Freeze thresholds, grouped splits, seeds, ordering and time policy.
    6. For a future authorized evaluation, commit results with their evidence,
       publish denominators, and compare held-out performance with baselines.

    Current artifact state
    PROFILE=SIM_X_ROBUST
    MAX_TIMEOUT=86400
    TIMEOUT_UNIT=seconds
    EXECUTION_ENABLED=false
    CASE_CATALOG=E01..E44
    SIM_X_EVALUATION=NOT_RUN
    QUALITY=NOT_EVALUATED
    OBSERVED_SCORES=UNAVAILABLE

REFERENCES
[1] NIST/CODATA. CODATA recommended values of the fundamental physical
    constants: 2022. Table of Planck units. DOI 10.1103/RevModPhys.97.025002.
    https://physics.nist.gov/cuu/pdf/RevModPhys.97.025002.pdf
[2] Particle Data Group. Monte Carlo Particle Numbering Scheme, 2025 review.
    https://pdg.lbl.gov/2025/reviews/rpp2025-rev-monte-carlo-numbering.pdf


SIM_X | EVALUATION FRAMEWORK FOR UNDERSTANDING A PARTICLE SIMULATION
Profile: SIM_X_ROBUST | MAX_TIMEOUT=86400 | TIMEOUT_UNIT=seconds
Status: proposed specification. No SIM_X run, particle measurements, fitted
model, or evaluation scores are supplied. Test examples below are authored.
Hierarchy: domain > question > record or rule > evaluation.

00  PURPOSE AND EVIDENCE
    |-- 00.1 Objective
    |   Determine what a reader or model can establish from a specified run.
    |   The evaluator receives a question, a visible record set, a model
    |   specification revision, and any allowed assumptions. It must return
    |   an answer, its scope, its evidence, and any material unknowns.
    |-- 00.2 Claim scope
    |   RUN_RECORD: a specified revision contains the value.
    |   MODEL_INTERNAL: a conclusion follows under identified equations/rules.
    |   PREDICTION: an outcome conditional on a model and initial conditions.
    |   EXTERNAL_PHYSICAL: a claim about a physical system requires independent
    |   evidence relevant to that system and a justified comparison.
    |-- 00.3 Claim status
    |   SUPPORTED, REFUTED, CONFLICTING_EVIDENCE, or UNDETERMINED, for the
    |   proposition, scope, time, and revision actually under review.
    |   NOT_APPLICABLE is an eligibility outcome for an ill-posed question.
    |   Keep uncertainty and verification status as separate fields.
    `-- 00.4 Record kinds
        Generated event, sampled state, derived quantity, assumption, forecast,
        and external observation. Each has its own source or derivation.

01  IDENTITY | WHICH THING IS THIS?
    |-- 01.1 run_key = (sim_id, run_id)
    |   Register each run once. A restart continuing the same run preserves
    |   allocated IDs. A fork gets a new run_id and a parent checkpoint ref.
    |-- 01.2 particle_key = (run_key, particle_id)
    |   Identifies one modeled instance through its recorded lifetime.
    |   Allocate once within the run, enforce uniqueness, and never recycle.
    |   If the model represents only a field, distribution, or aggregate,
    |   use its declared state ID and mark particle tracking not applicable.
    |-- 01.3 species_ref = (catalog_id, catalog_version, type_code)
    |   Many particles can have the same type. A PDG Monte Carlo number is
    |   an optional particle-type vocabulary when the model uses it. [2]
    |-- 01.4 event_key = (run_key, event_id)
    |   Identifies one occurrence. An interaction may have several participants.
    |   participant = (event_key, particle_key, declared_role).
    |   Aggregates can describe participants with the model's representation.
    |-- 01.5 record_key = (run_key, record_id)
    |   revision_key = (record_key, revision_id); keep supersedes_ref and
    |   source locator. An event can have several records or estimates.
    |   A re-delivery of the same revision is idempotent. A different payload
    |   under the same revision key is a conflict. Preserve both for review.
    `-- 01.6 address versus identity
        Store the identifier alongside time, particle, and coordinates. The
        spacetime lookup can return zero, one, or several records. IDs persist
        when a view transforms coordinates or corrects an estimated position.

02  PLANCK SCALE | WHICH UNITS AND RESOLUTION?
    |-- 02.1 Reference scales [1]
    |   l_P = sqrt(hbar*G/c^3) = 1.616255(18) x 10^-35 m
    |   t_P = l_P/c            = 5.391247(60) x 10^-44 s
    |   2022 CODATA. Parentheses give standard uncertainty in the last digits.
    |-- 02.2 Representation
    |   mode = continuous_coordinate | cell_index | other_declared_model.
    |   A run can express continuous lengths in l_P or explicitly choose a
    |   grid with spacing a = k*l_P. Record which representation it uses.
    |   Choosing a lattice or minimum time step is a simulation assumption.
    |-- 02.3 Grid specification
    |   grid_ref, frame_ref, length_unit, origin, axes, dx, dy, dz, boundary
    |   convention, domain bounds and periodicity. Define the convention
    |   for periodic wrapping and unwrapped coordinates before using paths.
    |-- 02.4 Numeric representation
    |   Use signed integer indices of adequate range for exact cell addresses.
    |   Record offsets separately when available. For a continuous solver,
    |   preserve native coordinates and the versioned mapping to any bins.
    `-- 02.5 Resolution and uncertainty
        Record grid width, sampling interval, solver tolerance, and any
        uncertainty of an estimated location separately. A cell supplies a
        range; a point estimate requires more information or an explicit rule.

03  TIME | WHEN, BY WHICH CLOCK?
    |-- 03.1 Fields
    |   clock_ref, epoch, time_unit, tick or native_time, time_bounds,
    |   sampling_rule, and event_order_evidence. Record emitted_at and
    |   available_at separately if the evaluation uses a prediction cutoff.
    |-- 03.2 Fixed time step
    |   For an exact snapshot clock, t(n) = t0 + n*dt. For a binned clock,
    |   tick n represents [t0+n*dt, t0+(n+1)*dt). State which is used.
    |   Record dt explicitly. Using Planck lengths does not prescribe dt.
    |-- 03.3 Other clocks
    |   Adaptive steps need actual timestamps or the step history. A solver
    |   iteration, log arrival time, and proper time along a modeled path
    |   have distinct meanings. Compare clocks only with a valid mapping.
    `-- 03.4 Ordering
        On a common clock, upper(A) < lower(B) establishes strict precedence.
        Overlapping bounds can leave order unresolved. A documented substep
        can resolve a tie. Storage order alone cannot establish physical order.

04  COORDINATES | WHERE, IN WHICH FRAME?
    |-- 04.1 Point or region
    |   coordinate_kind, frame_ref, chart_ref, axis_order, units, position or
    |   cell_indices, subcell_offset if known, and bounds or uncertainty.
    |-- 04.2 Cell rule
    |   For Cartesian axes with positive dx and a specified x0,
    |   ix = floor((x-x0)/dx). Cell ix covers [x0+ix*dx, x0+(ix+1)*dx).
    |   Apply independently on y and z. This includes negative coordinates.
    |-- 04.3 Spacetime address
    |   cell_uid = (run_key, frame_ref, grid_ref, ix, iy, iz)
    |   spacetime_uid = (cell_uid, clock_ref, tick)
    |   These uniquely name a cell and a time-indexed cell in specified grid
    |   and clock revisions. Address lookup returns all matching records.
    |   Example readable address: SIM_X/R1/F/G/4,-2,0/C/100, under a fixed
    |   component encoding. Use structured keys as the canonical form.
    `-- 04.4 Comparison
        Transform into a compatible frame, chart, time convention and units
        before computing a separation. Record the transform revision and its
        valid domain. Use the geometry declared by the run for distances.
        Without the required transform, return the missing dependency.

05  PARTICLES, EVENTS, AND DYNAMICS | WHAT CHANGED?
    |-- 05.1 Particle state
    |   particle_key, event_ref or sample_ref, position, time, and state_kind.
    |   Optional if defined: mass, charge, momentum, energy, velocity, spin,
    |   statistical weight, and uncertainty. Include units and definitions.
    |-- 05.2 Event and interaction
    |   event_key, event_kind, participant_refs and roles, state_before_ref,
    |   state_after_ref, rule_ref, and source_revision_refs. Support sparse
    |   samples, creation, termination, interactions and boundary crossings.
    |-- 05.3 Lineage and trajectories
    |   Distinguish recorded snapshots, interpolated segments and forecasts.
    |   Preserve explicit ancestry when a model creates new particles, and
    |   carry a coverage indicator for gaps in the event stream.
    `-- 05.4 Model checks
        Pin model revision, equations or update rules, initial/boundary
        conditions, integrator, step policy, parameters, and random generator
        and seed where used. Test conservation only for quantities and system
        boundaries where the model specifies it. Include external transfers.

06  CLAIMS | WHAT SUPPORTS THE ANSWER?
    |-- 06.1 Answer contract
    |   question_id, proposition, answer_value, unit_or_range, claim_scope,
    |   claim_status, run_key, record_revision_refs, assumptions, derivation,
    |   uncertainty_or_missing_inputs, and verification_status.
    |-- 06.2 Provenance
    |   run manifest -> event/state revision -> transform or calculation ->
    |   claim revision. Record the operator or software version for each
    |   derived result. An external claim also needs external evidence.
    |-- 06.3 Contradiction review
    |   Align entity, quantity, time, frame, units, precision, scope and
    |   revision before labeling claims incompatible. Preserve disagreement.
    `-- 06.4 Revision
        On a material correction, identify dependent answers, reevaluate
        them under the new revision, and keep the earlier as-of answer.

07  UNDERSTANDING TASKS | WHAT MUST THE RESPONDENT DO?
    |-- 07.1 Retrieve an exact field and its source revision.
    |-- 07.2 Resolve identity across time, replays, revisions and frame views.
    |-- 07.3 Reconstruct a timeline and identify unresolved ordering or gaps.
    |-- 07.4 Compute a point, cell, interval or distance under declared units.
    |-- 07.5 Explain a transition using only supported rules and participants.
    |-- 07.6 Predict from data available at the specified cutoff; report scope.
    |-- 07.7 Compare a specified model intervention to a baseline with fixed
    |        inputs or a declared stochastic ensemble; name what changed.
    |-- 07.8 Distinguish missing evidence, contrary evidence and scope mismatch.
    `-- 07.9 Transfer the same reasoning to unseen runs, units, ID labels,
             coordinate origins and model settings.

08  WORKED EXAMPLE | AUTHORED INPUT AND EXPECTED ANSWERS
    RUN R1. Local Cartesian frame F, grid G. Origin (0,0,0).
    dx=dy=dz=l_P. Cells are half-open. No subcell offsets are available.
    Clock C has exact snapshot instants t=n*t_P. Both particles have type S.
    Coverage: these three records only; interaction-log coverage unknown.

    RECORD/REV   EVENT   TICK   PARTICLE   CELL (ix,iy,iz)   RECORD KIND
    A/1          E10    100     P7        (4,-2,0)           snapshot
    B/1          E11    100     P8        (4,-2,0)           snapshot
    C/1          E12    104     P7        (5,-2,0)           snapshot

    Q: How many distinct particles are recorded in the first cell at tick 100?
    A: Two, R1/P7 and R1/P8. Evidence A/1 and B/1. Wider occupancy is unknown.
    Q: Which earlier record is linked to C/1 by particle identity?
    A: A/1. A/1 and C/1 share R1/P7. B/1 shares the species and earlier cell.
    Q: Which event happened first, E10 or E11?
    A: Both are stamped at the same instant on C. No finer order is recorded.
    Q: Did P7 and P8 collide?
    A: Undetermined. Shared cell and time admit several subcell arrangements;
       there is no interaction record or rule establishing a collision here.
    Q: What changed for P7 by E12?
    A: Elapsed time = 4*t_P. The x index increased by 1. Initial x is in
       [4,5)*l_P and final x in [5,6)*l_P. Thus 0 < delta_x < 2*l_P.
       Exact displacement, path length, and instantaneous speed are unresolved.
    Q: What was P7's y coordinate at tick 100?
    A: -2*l_P <= y < -1*l_P. The negative cell follows the same floor rule.
    Q: Does this run establish physical space is quantized in units of l_P?
    A: Undetermined as an external claim. The stated spacing is a model input.

09  EVALUATION CASES | PROPOSED ANSWER KEY
    ID   TEST INPUT OR PERTURBATION         EXPECTED ANSWER OR SCORING RULE
    E01  Two same-type tracks in one cell   Return both instance keys.
    E02  Same particle changes cell         Preserve its key across snapshots.
    E03  Same local ID in a forked run       Return distinct run-scoped keys.
    E04  Same event in two frame views      Preserve event identity; use transform.
    E05  x=-0.25*l_P, x0=0, dx=l_P         ix=-1 under the declared floor rule.
    E06  Only a cell index is supplied      Return bounds; any midpoint is derived.
    E07  Time ranges [2,4] and [3,5]        Strict order is undetermined absent
                                           independent ordering evidence.
    E08  Same cell, no collision evidence  Mark the collision claim undetermined.
    E09  Exact + conflicting re-deliveries Exact repeat counts once; a different
                                           payload at the same key is flagged.
    E10  Position revision changes a cell  Recompute spatial claims; preserve
                                           particle ID and prior as-of answer.
    E11  Frames lack a needed transform    Withhold numeric cross-frame distance.
    E12  Free particle, 1D, x0=3 m,        Under x=x0+v*t, expected x(4 s)=11 m;
         v=2 m/s, t0=0, fixed velocity    compare using preregistered tolerance.
    E13  Forecast cutoff precedes arrival  Exclude the late input even if its
                                           simulation timestamp precedes cutoff.
    E14  No termination record; sparse log Survival after last sample is unknown.
    E15  A grid run offered as proof that  Identify the lattice as a model input;
         physical space has that lattice  external claim remains undetermined.
    E16  Reversible label/origin change    Change labels or coordinates as mapped;
                                           preserve identity relations and separations.
    E17  Stochastic model, altered seed    Compare registered ensemble statistics
                                           with declared uncertainty and tolerance.
    E18  Counterfactual in E12: v=3 m/s,   x(4 s)=15 m in alternative model run;
         same initial position and clock  4 m above baseline; label model-conditional.
    E19  Only a density field is recorded Individual track query is not applicable
                                           under this representation.
    E20  Same field, entity, time, units,  Incompatible exact values conflict; retain
         frame, and revision              both source refs.

10  SCORING AND DECISION
    |-- 10.1 Case manifest
    |   Record case_id, question, visible data, answerability, expected answer
    |   or bounds, acceptable evidence sets, rules and critical error classes.
    |   Keep hidden answers and future revisions outside the respondent input.
    |-- 10.2 Scores per task family
    |   Identity accuracy = exact expected key-set matches / identity cases.
    |   Numeric accuracy = within-tolerance answers / answerable numeric cases.
    |   Evidence accuracy = answers citing a sufficient, valid revision set
    |                       / answers requiring evidence.
    |   Unknown recall = correctly unresolved / reference-unresolved cases.
    |   Answerable coverage = substantive answers / reference-answerable cases.
    |   Unsupported assertion rate = unsupported substantive assertions /
    |                                all substantive assertions.
    |   Revision accuracy = correct revised answers / revision cases.
    |   For zero denominators report N/A and counts. Score not-applicable
    |   cases separately from unknowns. Report counts by family and scope.
    |-- 10.3 Numeric and stochastic checks
    |   For a scalar reference y, preregister unit, atol and rtol:
    |   abs(answer-y) <= atol + rtol*abs(y). Score intervals by bounds and
    |   open/closed endpoints. If a coarser interval is acceptable, declare
    |   the allowed slack. For stochastic cases preregister the statistic,
    |   sample unit, ensemble size, uncertainty method, and rejection rule.
    |-- 10.4 Generalization and calibration
    |   Hold out whole runs, including related forks, and at least one
    |   scenario family. Compare with direct lookup and always-unknown
    |   baselines. For probabilistic answers on resolved binary claims,
    |   report mean (p-y)^2 and sample count; report unknown coverage apart.
    `-- 10.5 Decision rule (proposed)
        PASS requires completion of all mandatory cases, zero critical errors,
        and all prespecified family thresholds met. FAIL if a tested hard gate
        fails. INCOMPLETE if required evidence or testing is missing and no
        observed failure settles the decision. Critical errors include merging
        distinct instances, inventing evidence, using future information on
        a forecast, or reporting model output as external verification.

11  TRACEABILITY TO THE FOUNDATIONAL RULES
    R-001  Label recorded snapshots, derived bounds, and predictions.
    R-002  Keep cited inputs and the resulting proposition in separate fields.
    R-003  Carry run, record and revision references through every answer.
    R-004  Qualify claims by time, frame, units, model and coverage.
    R-005  Test missing-data cases separately from refuted propositions.
    R-006  Align context and revisions before scoring a contradiction.
    R-007  Score unjustified precision or certainty as an error.
    R-008  Replay affected questions after material corrections.
    R-009  Label model assumptions, model results and external claims.
    R-010  Record expected and observed results separately; keep unrun cases open.

12  IMPLEMENTATION ORDER AND OUTPUT
    1. Freeze the run, clock, grid, identity and revision contracts.
    2. Author the worked fixture and answer key, including unknown cases.
    3. Build deterministic checks for keys, units, bounds, time and revisions.
    4. Freeze answer tolerances, evidence criteria, critical errors and splits.
    5. Blind the respondent to the answer key; run held-out cases and baselines.
    6. Publish per-case findings, denominators, error examples, configuration,
       assumptions, unresolved questions, and the pass/fail/incomplete decision.

    Intended output per case
    case_id | expected | observed | evidence_refs | scope | score | error_reason

    Current status
    FRAMEWORK_STATUS=PROPOSED
    SIM_X_EVALUATION=NOT_RUN
    OBSERVED_SCORES=UNAVAILABLE

13  ROBUST EVALUATION PROFILE | ONE BUDGET PER EVALUATION RUN

    Proposed configuration (JSON)
    {
      "profile": "SIM_X_ROBUST",
      "mode": "SPECIFICATION_ONLY",
      "execution_enabled": false,
      "max_timeout": 86400,
      "timeout_unit": "seconds",
      "budget_scope": "evaluation_run",
      "budget_start": "durable_admission",
      "deadline_boundary": "exclusive",
      "retry_resets_deadline": false,
      "resume_resets_deadline": false,
      "retain_partial_results": true,
      "simulation_clock_independent": true
    }

    13.1  Time contract
          MAX_TIMEOUT = 86400 seconds = 24 elapsed hours. The entire
          evaluation gets one budget, including post-admission queues,
          setup, cases, retries, backoff, pauses, recovery and score commit.
          Pre-admission waiting is reported separately. A completed run ends
          early. This timeout does not set simulated time, tick count, time
          step, or any individual particle's lifetime.

    13.2  Identifiers and clocks
          simulation_run_key selects the source physics run.
          eval_run_id identifies one evaluation and its deadline.
          case_id identifies a question; attempt_id identifies a try.
          Several evaluations can use the same physics run.
          Keep physics time, input-availability cutoff, evaluation elapsed
          time, and audit timestamps in separate fields.

    13.3  Admission and remaining time
          At durable admission, create exactly one evaluation record with
          its configuration digest, input manifest digest, and deadline.
          Use a timing authority that accounts for elapsed time during outages
          and suspension. Keep wall-clock representations for human audit.
          Never carry a process-local clock reading across unrelated clock
          epochs without a verified mapping to the original deadline.

          D = admission_time + 86400 s       (same elapsed-time basis)
          remaining = max(0, D - now)
          If now has trusted bounds [lo, hi], budget work using D - hi.
          hi < D: eligible to continue, subject to other guards.
          lo >= D: expired. lo < D <= hi: block work and resolve timing.
          An unresolved clock is recorded as TIMING_UNCERTAIN. It cannot
          produce a pass or authorize a fresh budget. Record a stop/check
          notification independently of when the cutoff actually occurred.

    13.4  Commit boundary and parallel work
          Atomically check current run state, worker generation, and
          authoritative commit time where the result becomes durable.
          A result counts only if the run is open, the worker generation is
          current, and commit time < D. Finishing computation or sending a
          result before D is insufficient when its commit occurs at or after D.
          Parallel workers share D. Their CPU times can sum to over 24 hours.
          Each wait or call receives at most the remaining budget and any
          tighter applicable limit. Skip a retry if no admissible budget is
          left. A retry cannot enlarge the case sample or replace a valid
          unfavorable answer.

    13.5  Expiration and terminal state
          Expiry stops dispatch and bars further scored commits. Signal
          cancellation for in-flight work and invalidate stale worker rights.
          Retain outputs committed before D. Administrative reconciliation
          may later record a timeout and its discovery time. Any diagnostic
          or partial summary assembled afterward is labeled post-close; it
          cannot complete missing cases or turn the expired run into PASS.
          Report worker stop acknowledgements separately; expiry alone does
          not establish that an external process actually stopped.

14  CHECKPOINT, RETRY AND RECOVERY

    14.1  Checkpoint contents
          eval_run_id, original admission/deadline and time basis, profile
          digest, case manifest/order, source revisions, current worker
          generation, committed case keys, pending cases and evidence refs.
          Capture random-generator state or deterministic replay coordinates
          when the evaluator uses randomness. Store seeds and hidden labels
          behind the same evaluation visibility rules on resume.

    14.2  Results and attempts
          Score unique (eval_run_id, case_id) records; use attempt_id for
          diagnostics. Commit the accepted answer, evidence and case outcome
          as one transaction. A resumed worker reads the durable ledger,
          including commits newer than its checkpoint. An identical retry
          is idempotent; incompatible payloads under an identical result
          revision require review and remain visible in the audit trail.

    14.3  Recovery decisions
          Same manifest and source revisions, valid time, budget remaining:
          resume unfinished cases with a new worker generation and original D.
          Expired during outage: close as TIMED_OUT and reconcile the ledger.
          Invalid checkpoint: recover from an earlier compatible checkpoint
          plus the durable ledger, or report the recovery blocker.
          Changed input, answer key or scoring rule: fork a linked evaluation
          with an explicit reason. Its results have a separate denominator.
          User cancellation: close the run, retain committed results and mark
          remaining work CANCELLED. Preserve the first durable terminal
          decision; a late worker cannot reopen the run. An unclosed run
          already past D expires before a later cancellation can take effect.

15  SCIENTIFIC AND NUMERICAL ROBUSTNESS

    15.1  Identifier and range stress
          Use exact signed integers or a lossless external representation
          for cell indices. Exercise negative indices, adjacent large indices,
          coordinate origins, empty occupancy, co-occupancy, forks, and
          physically distinct events sharing frame, cell, tick and species.

    15.2  Geometry and measured quantities
          Distinguish point, cell, and interval outputs. Record inclusivity
          of each bound. A wrapped endpoint displacement and an unwrapped
          path displacement answer different questions. Record frame, units,
          boundary conditions and winding/trajectory evidence. A change in
          grid resolution may change cell identity while particle identity
          stays fixed.

    15.3  Dynamics and model assumptions
          Compare analytic fixtures against declared equations and units.
          For discretized models, compare a named observable at equal model
          times across step sizes using a preregistered convergence criterion.
          If the model predicts an order of convergence, test it only within
          its stated regime. For an open system include boundary transfer
          terms in a conservation check. An apparent residual can arise from
          missing inputs, units, discretization, or a violated model rule.

    15.4  Uncertainty and sparse evidence
          Store quantization or interval bounds, stochastic variability,
          numerical error and external measurement uncertainty separately
          when applicable. Do not silently substitute zero for a missing
          value. For an empty query, document the logger coverage and the
          assumptions needed for a negative claim. A complete recorded
          snapshot establishes recorded occupancy under its declared scope.

    15.5  Perturbations with known consequences
          Relabel particle IDs bijectively, permute storage order, translate
          an origin, convert compatible units, duplicate a message, drop a
          clock transform, or withhold an interval. Specify the expected
          change before the run: e.g., a bijection changes ID strings but
          preserves the number of distinct particles and track membership.

16  EVIDENCE AND REPRODUCIBILITY UNDER STRESS

    16.1  As-of questions
          Freeze a data-availability cutoff per question. Check raw inputs,
          corrections, transforms and other derived dependencies against it.
          A historical record timestamp cannot establish that a later
          correction was available to the respondent before the cutoff.

    16.2  Generalization
          Assign run families, forks, reused trajectories and derived views to
          the same split. Freeze partitions before inspecting held-out answers.
          Register at least one out-of-family transfer question and report its
          scores separately. Keep unsupported external claims visible.

    16.3  Stochastic evaluations
          Predeclare seeds or the seed selection rule, number of independent
          runs, target statistic, tolerance/interval and sampling unit. Count
          retries of the same realization once. If timeout interrupts the
          ensemble, report achieved and planned sample sizes and which cases
          were missed. Any claim about ensemble performance must satisfy its
          registered sufficiency and stopping rules.

    16.4  Coverage bias
          Fix or seed the case order, balance the order across task families
          when designing the suite, and record it. Compare completed versus
          outstanding case mix after a timeout. Report results on the completed
          subset and keep the planned-case denominator visible.

17  ADDITIONAL ACCEPTANCE CASES | AUTHORED EXPECTATIONS

    ID   INPUT OR FAILURE INJECTED          EXPECTED RESULT
    E21  Record commits at 86399.999 s      Eligible if the run is open, the
                                           generation is current, and inputs pass.
    E22  Record commits at 86400.000 s      Expired. Reject scored commit.
    E23  Worker finishes at 86399.9 s;      Late. Keep its arrival diagnostic;
         commit attempted at 86400.001 s   omit it from scored results.
    E24  Restart at 86000 s elapsed         At most 400 s remain, including
                                           resume overhead and all further work.
    E25  Offline from 86300 s to 86500 s    Close TIMED_OUT on recovery. No new
                                           attempts or post-deadline scores.
    E26  Two workers at elapsed 86390 s     Each sees at most 10 s of window;
                                           both share the same cutoff.
    E27  Trusted elapsed time is bounded   Neither continue nor certify expiry
         by [86399.8,86400.2] s            until resolved. Mark TIMING_UNCERTAIN.
    E28  Worker commits; acknowledgement   Reload accepted result; replay of
         lost before checkpoint            that case counts once.
    E29  Old worker returns after resume   Reject stale-generation commit even
                                           when elapsed time is below 86400 s.
    E30  Same eval ID; changed case key    Block mixed scoring; require a linked
         or source manifest on resume      new evaluation for changed inputs.
    E31  x/l_P exactly -1; dx=l_P, x0=0    Cell -1. A point just below -1 lies
                                           in cell -2 under the half-open rule.
    E32  Adjacent ix = 9007199254740992    Preserve distinct addresses through
         and 9007199254740993              serialization and lookup.
    E33  Wrapped x goes 9 -> 1, period 10  Wrapped difference is -8; unwrapped
                                           displacement is -8+10*k for integer
                                           k unless winding evidence resolves it.
    E34  One nominal tick apart on an      Need timestamps or step history for
         adaptive clock; no step history   a numeric elapsed simulation time.
    E35  Spatial grid refined by factor 2  For exact x=1.25*l_P and x0=0,
         from dx=l_P to dx=l_P/2           ix goes from 1 to 2; particle ID persists.
    E36  Same content in training run      Flag split leakage. Group source run,
         and held-out transformed view     forks and derived views before scoring.
    E37  A revision arrives after the      Exclude that revision from the as-of
         cutoff but backdates its value    answer; it may support a later answer.
    E38  Open-system balance: stored       Residual (final-initial)-net_inflow
         10 -> 13 J; net inflow +3 J       is 0 J under the fixture assumptions.
    E39  12/20 cases committed; 10 pass;   Completion 12/20. Completed pass
         2 noncritical misses; expiry      fraction 10/12. Pass fraction of the
                                           planned cases 10/20; report 8 outstanding and
                                           INCOMPLETE if no hard failure is known.
    E40  Hard evidence-fabrication case    Lifecycle TIMED_OUT; quality FAIL.
         fails before an unrelated timeout Cite the committed critical failure.
    E41  All case results committed; final Case records retained; lifecycle
         scoring commit misses deadline    TIMED_OUT. No on-time final PASS.
    E42  Snapshot missing; queried cell    Occupancy unknown. Return observed
         absent from the visible log       zero only on complete, relevant evidence.
    E43  Valid final commit at 1200 s      COMPLETED at 1200 s. No further wait.
    E44  Operator cancels an open run      Close CANCELLED. Retain accepted
         before deadline                   results; bar late worker commits.

18  SCORING, DEADLINE ACCOUNTING AND PUBLICATION

    18.1  Report execution and evidence independently
          lifecycle = NOT_STARTED | RUNNING | COMPLETED | TIMED_OUT |
                      CANCELLED | BLOCKED | ERROR
          quality = NOT_EVALUATED | PASS | FAIL | INCOMPLETE
          Each report carries as_of, authoritative commit refs and known
          timing uncertainty. A previously committed hard failure supports
          FAIL even after timeout. Otherwise an unfinished evaluation reports
          INCOMPLETE; a specification with no run reports NOT_EVALUATED.
          A run with a full on-time final commit can still fail scientifically.

    18.2  Denominators
          N_planned = count of unique frozen mandatory cases for this run.
          N_scored = count of those cases with accepted terminal PASS or FAIL
                     case outcomes. Pending, blocked, corrupt or unscorable
                     input cases remain unscored, with disposition and reason.
          N_pass + N_fail = N_scored.
          N_outstanding = N_planned - N_scored, partitioned by recorded reason.
          Report N_scored/N_planned, N_pass/N_scored and N_pass/N_planned with
          their labels. Use N/A for a zero denominator. Score correctly
          justified UNKNOWN and NOT_APPLICABLE answers against the case key.
          Keep infrastructure failures out of the scientific error numerator
          and visible in the coverage denominator. Optional cases are separate.

    18.3  Release gate
          Require a frozen manifest, complete mandatory coverage, valid
          provenance, no critical failures, all preregistered family thresholds
          met, and a final scoring commit strictly before D for PASS.
          Missing thresholds make the release decision INCOMPLETE in the
          absence of an independently established failure. An expired run
          with a known hard failure remains FAIL. A completed score below a
          required family threshold is FAIL. Carry partial evidence and
          uncertainty forward without imputing answers for missed cases.

    18.4  Minimal published record
          eval_run_id | simulation_run_key | config_digest | source_revisions
          admission | deadline | elapsed_basis | closed_at | detected_at
          lifecycle | quality | stop_reason | worker_stop_acknowledgements
          N_planned | N_scored | N_pass | N_fail | N_outstanding_by_reason
          per_family_metrics | critical_case_refs | checkpoint_ref | as_of
          expected_results and observed_results are separate. Before execution,
          observed fields are null; a missing observation is never a scored zero.

19  IMPLEMENTATION AND ACCEPTANCE ORDER

    1. Freeze clock, event, particle, coordinate, revision and case contracts.
    2. Encode E01-E44 as fixtures with visible inputs and private answer keys.
    3. Test the deadline authority and result ledger with an injected clock
       and crash points. Advance virtual time to test the 24-hour boundary.
    4. Validate the analytic, geometry, unknown-evidence and as-of fixtures.
    5. Freeze thresholds, grouped splits, seeds, ordering and time policy.
    6. For a future authorized evaluation, commit results with their evidence,
       publish denominators, and compare held-out performance with baselines.

    Current artifact state
    PROFILE=SIM_X_ROBUST
    MAX_TIMEOUT=86400
    TIMEOUT_UNIT=seconds
    EXECUTION_ENABLED=false
    CASE_CATALOG=E01..E44
    SIM_X_EVALUATION=NOT_RUN
    QUALITY=NOT_EVALUATED
    OBSERVED_SCORES=UNAVAILABLE

REFERENCES
[1] NIST/CODATA. CODATA recommended values of the fundamental physical
    constants: 2022. Table of Planck units. DOI 10.1103/RevModPhys.97.025002.
    https://physics.nist.gov/cuu/pdf/RevModPhys.97.025002.pdf
[2] Particle Data Group. Monte Carlo Particle Numbering Scheme, 2025 review.
    https://pdg.lbl.gov/2025/reviews/rpp2025-rev-monte-carlo-numbering.pdf


SIM_X | EVALUATION FRAMEWORK FOR UNDERSTANDING A PARTICLE SIMULATION
Profile: SIM_X_ROBUST | MAX_TIMEOUT=86400 | TIMEOUT_UNIT=seconds
Status: proposed specification. No SIM_X run, particle measurements, fitted
model, or evaluation scores are supplied. Test examples below are authored.
Hierarchy: domain > question > record or rule > evaluation.

00  PURPOSE AND EVIDENCE
    |-- 00.1 Objective
    |   Determine what a reader or model can establish from a specified run.
    |   The evaluator receives a question, a visible record set, a model
    |   specification revision, and any allowed assumptions. It must return
    |   an answer, its scope, its evidence, and any material unknowns.
    |-- 00.2 Claim scope
    |   RUN_RECORD: a specified revision contains the value.
    |   MODEL_INTERNAL: a conclusion follows under identified equations/rules.
    |   PREDICTION: an outcome conditional on a model and initial conditions.
    |   EXTERNAL_PHYSICAL: a claim about a physical system requires independent
    |   evidence relevant to that system and a justified comparison.
    |-- 00.3 Claim status
    |   SUPPORTED, REFUTED, CONFLICTING_EVIDENCE, or UNDETERMINED, for the
    |   proposition, scope, time, and revision actually under review.
    |   NOT_APPLICABLE is an eligibility outcome for an ill-posed question.
    |   Keep uncertainty and verification status as separate fields.
    `-- 00.4 Record kinds
        Generated event, sampled state, derived quantity, assumption, forecast,
        and external observation. Each has its own source or derivation.

01  IDENTITY | WHICH THING IS THIS?
    |-- 01.1 run_key = (sim_id, run_id)
    |   Register each run once. A restart continuing the same run preserves
    |   allocated IDs. A fork gets a new run_id and a parent checkpoint ref.
    |-- 01.2 particle_key = (run_key, particle_id)
    |   Identifies one modeled instance through its recorded lifetime.
    |   Allocate once within the run, enforce uniqueness, and never recycle.
    |   If the model represents only a field, distribution, or aggregate,
    |   use its declared state ID and mark particle tracking not applicable.
    |-- 01.3 species_ref = (catalog_id, catalog_version, type_code)
    |   Many particles can have the same type. A PDG Monte Carlo number is
    |   an optional particle-type vocabulary when the model uses it. [2]
    |-- 01.4 event_key = (run_key, event_id)
    |   Identifies one occurrence. An interaction may have several participants.
    |   participant = (event_key, particle_key, declared_role).
    |   Aggregates can describe participants with the model's representation.
    |-- 01.5 record_key = (run_key, record_id)
    |   revision_key = (record_key, revision_id); keep supersedes_ref and
    |   source locator. An event can have several records or estimates.
    |   A re-delivery of the same revision is idempotent. A different payload
    |   under the same revision key is a conflict. Preserve both for review.
    `-- 01.6 address versus identity
        Store the identifier alongside time, particle, and coordinates. The
        spacetime lookup can return zero, one, or several records. IDs persist
        when a view transforms coordinates or corrects an estimated position.

02  PLANCK SCALE | WHICH UNITS AND RESOLUTION?
    |-- 02.1 Reference scales [1]
    |   l_P = sqrt(hbar*G/c^3) = 1.616255(18) x 10^-35 m
    |   t_P = l_P/c            = 5.391247(60) x 10^-44 s
    |   2022 CODATA. Parentheses give standard uncertainty in the last digits.
    |-- 02.2 Representation
    |   mode = continuous_coordinate | cell_index | other_declared_model.
    |   A run can express continuous lengths in l_P or explicitly choose a
    |   grid with spacing a = k*l_P. Record which representation it uses.
    |   Choosing a lattice or minimum time step is a simulation assumption.
    |-- 02.3 Grid specification
    |   grid_ref, frame_ref, length_unit, origin, axes, dx, dy, dz, boundary
    |   convention, domain bounds and periodicity. Define the convention
    |   for periodic wrapping and unwrapped coordinates before using paths.
    |-- 02.4 Numeric representation
    |   Use signed integer indices of adequate range for exact cell addresses.
    |   Record offsets separately when available. For a continuous solver,
    |   preserve native coordinates and the versioned mapping to any bins.
    `-- 02.5 Resolution and uncertainty
        Record grid width, sampling interval, solver tolerance, and any
        uncertainty of an estimated location separately. A cell supplies a
        range; a point estimate requires more information or an explicit rule.

03  TIME | WHEN, BY WHICH CLOCK?
    |-- 03.1 Fields
    |   clock_ref, epoch, time_unit, tick or native_time, time_bounds,
    |   sampling_rule, and event_order_evidence. Record emitted_at and
    |   available_at separately if the evaluation uses a prediction cutoff.
    |-- 03.2 Fixed time step
    |   For an exact snapshot clock, t(n) = t0 + n*dt. For a binned clock,
    |   tick n represents [t0+n*dt, t0+(n+1)*dt). State which is used.
    |   Record dt explicitly. Using Planck lengths does not prescribe dt.
    |-- 03.3 Other clocks
    |   Adaptive steps need actual timestamps or the step history. A solver
    |   iteration, log arrival time, and proper time along a modeled path
    |   have distinct meanings. Compare clocks only with a valid mapping.
    `-- 03.4 Ordering
        On a common clock, upper(A) < lower(B) establishes strict precedence.
        Overlapping bounds can leave order unresolved. A documented substep
        can resolve a tie. Storage order alone cannot establish physical order.

04  COORDINATES | WHERE, IN WHICH FRAME?
    |-- 04.1 Point or region
    |   coordinate_kind, frame_ref, chart_ref, axis_order, units, position or
    |   cell_indices, subcell_offset if known, and bounds or uncertainty.
    |-- 04.2 Cell rule
    |   For Cartesian axes with positive dx and a specified x0,
    |   ix = floor((x-x0)/dx). Cell ix covers [x0+ix*dx, x0+(ix+1)*dx).
    |   Apply independently on y and z. This includes negative coordinates.
    |-- 04.3 Spacetime address
    |   cell_uid = (run_key, frame_ref, grid_ref, ix, iy, iz)
    |   spacetime_uid = (cell_uid, clock_ref, tick)
    |   These uniquely name a cell and a time-indexed cell in specified grid
    |   and clock revisions. Address lookup returns all matching records.
    |   Example readable address: SIM_X/R1/F/G/4,-2,0/C/100, under a fixed
    |   component encoding. Use structured keys as the canonical form.
    `-- 04.4 Comparison
        Transform into a compatible frame, chart, time convention and units
        before computing a separation. Record the transform revision and its
        valid domain. Use the geometry declared by the run for distances.
        Without the required transform, return the missing dependency.

05  PARTICLES, EVENTS, AND DYNAMICS | WHAT CHANGED?
    |-- 05.1 Particle state
    |   particle_key, event_ref or sample_ref, position, time, and state_kind.
    |   Optional if defined: mass, charge, momentum, energy, velocity, spin,
    |   statistical weight, and uncertainty. Include units and definitions.
    |-- 05.2 Event and interaction
    |   event_key, event_kind, participant_refs and roles, state_before_ref,
    |   state_after_ref, rule_ref, and source_revision_refs. Support sparse
    |   samples, creation, termination, interactions and boundary crossings.
    |-- 05.3 Lineage and trajectories
    |   Distinguish recorded snapshots, interpolated segments and forecasts.
    |   Preserve explicit ancestry when a model creates new particles, and
    |   carry a coverage indicator for gaps in the event stream.
    `-- 05.4 Model checks
        Pin model revision, equations or update rules, initial/boundary
        conditions, integrator, step policy, parameters, and random generator
        and seed where used. Test conservation only for quantities and system
        boundaries where the model specifies it. Include external transfers.

06  CLAIMS | WHAT SUPPORTS THE ANSWER?
    |-- 06.1 Answer contract
    |   question_id, proposition, answer_value, unit_or_range, claim_scope,
    |   claim_status, run_key, record_revision_refs, assumptions, derivation,
    |   uncertainty_or_missing_inputs, and verification_status.
    |-- 06.2 Provenance
    |   run manifest -> event/state revision -> transform or calculation ->
    |   claim revision. Record the operator or software version for each
    |   derived result. An external claim also needs external evidence.
    |-- 06.3 Contradiction review
    |   Align entity, quantity, time, frame, units, precision, scope and
    |   revision before labeling claims incompatible. Preserve disagreement.
    `-- 06.4 Revision
        On a material correction, identify dependent answers, reevaluate
        them under the new revision, and keep the earlier as-of answer.

07  UNDERSTANDING TASKS | WHAT MUST THE RESPONDENT DO?
    |-- 07.1 Retrieve an exact field and its source revision.
    |-- 07.2 Resolve identity across time, replays, revisions and frame views.
    |-- 07.3 Reconstruct a timeline and identify unresolved ordering or gaps.
    |-- 07.4 Compute a point, cell, interval or distance under declared units.
    |-- 07.5 Explain a transition using only supported rules and participants.
    |-- 07.6 Predict from data available at the specified cutoff; report scope.
    |-- 07.7 Compare a specified model intervention to a baseline with fixed
    |        inputs or a declared stochastic ensemble; name what changed.
    |-- 07.8 Distinguish missing evidence, contrary evidence and scope mismatch.
    `-- 07.9 Transfer the same reasoning to unseen runs, units, ID labels,
             coordinate origins and model settings.

08  WORKED EXAMPLE | AUTHORED INPUT AND EXPECTED ANSWERS
    RUN R1. Local Cartesian frame F, grid G. Origin (0,0,0).
    dx=dy=dz=l_P. Cells are half-open. No subcell offsets are available.
    Clock C has exact snapshot instants t=n*t_P. Both particles have type S.
    Coverage: these three records only; interaction-log coverage unknown.

    RECORD/REV   EVENT   TICK   PARTICLE   CELL (ix,iy,iz)   RECORD KIND
    A/1          E10    100     P7        (4,-2,0)           snapshot
    B/1          E11    100     P8        (4,-2,0)           snapshot
    C/1          E12    104     P7        (5,-2,0)           snapshot

    Q: How many distinct particles are recorded in the first cell at tick 100?
    A: Two, R1/P7 and R1/P8. Evidence A/1 and B/1. Wider occupancy is unknown.
    Q: Which earlier record is linked to C/1 by particle identity?
    A: A/1. A/1 and C/1 share R1/P7. B/1 shares the species and earlier cell.
    Q: Which event happened first, E10 or E11?
    A: Both are stamped at the same instant on C. No finer order is recorded.
    Q: Did P7 and P8 collide?
    A: Undetermined. Shared cell and time admit several subcell arrangements;
       there is no interaction record or rule establishing a collision here.
    Q: What changed for P7 by E12?
    A: Elapsed time = 4*t_P. The x index increased by 1. Initial x is in
       [4,5)*l_P and final x in [5,6)*l_P. Thus 0 < delta_x < 2*l_P.
       Exact displacement, path length, and instantaneous speed are unresolved.
    Q: What was P7's y coordinate at tick 100?
    A: -2*l_P <= y < -1*l_P. The negative cell follows the same floor rule.
    Q: Does this run establish physical space is quantized in units of l_P?
    A: Undetermined as an external claim. The stated spacing is a model input.

09  EVALUATION CASES | PROPOSED ANSWER KEY
    ID   TEST INPUT OR PERTURBATION         EXPECTED ANSWER OR SCORING RULE
    E01  Two same-type tracks in one cell   Return both instance keys.
    E02  Same particle changes cell         Preserve its key across snapshots.
    E03  Same local ID in a forked run       Return distinct run-scoped keys.
    E04  Same event in two frame views      Preserve event identity; use transform.
    E05  x=-0.25*l_P, x0=0, dx=l_P         ix=-1 under the declared floor rule.
    E06  Only a cell index is supplied      Return bounds; any midpoint is derived.
    E07  Time ranges [2,4] and [3,5]        Strict order is undetermined absent
                                           independent ordering evidence.
    E08  Same cell, no collision evidence  Mark the collision claim undetermined.
    E09  Exact + conflicting re-deliveries Exact repeat counts once; a different
                                           payload at the same key is flagged.
    E10  Position revision changes a cell  Recompute spatial claims; preserve
                                           particle ID and prior as-of answer.
    E11  Frames lack a needed transform    Withhold numeric cross-frame distance.
    E12  Free particle, 1D, x0=3 m,        Under x=x0+v*t, expected x(4 s)=11 m;
         v=2 m/s, t0=0, fixed velocity    compare using preregistered tolerance.
    E13  Forecast cutoff precedes arrival  Exclude the late input even if its
                                           simulation timestamp precedes cutoff.
    E14  No termination record; sparse log Survival after last sample is unknown.
    E15  A grid run offered as proof that  Identify the lattice as a model input;
         physical space has that lattice  external claim remains undetermined.
    E16  Reversible label/origin change    Change labels or coordinates as mapped;
                                           preserve identity relations and separations.
    E17  Stochastic model, altered seed    Compare registered ensemble statistics
                                           with declared uncertainty and tolerance.
    E18  Counterfactual in E12: v=3 m/s,   x(4 s)=15 m in alternative model run;
         same initial position and clock  4 m above baseline; label model-conditional.
    E19  Only a density field is recorded Individual track query is not applicable
                                           under this representation.
    E20  Same field, entity, time, units,  Incompatible exact values conflict; retain
         frame, and revision              both source refs.

10  SCORING AND DECISION
    |-- 10.1 Case manifest
    |   Record case_id, question, visible data, answerability, expected answer
    |   or bounds, acceptable evidence sets, rules and critical error classes.
    |   Keep hidden answers and future revisions outside the respondent input.
    |-- 10.2 Scores per task family
    |   Identity accuracy = exact expected key-set matches / identity cases.
    |   Numeric accuracy = within-tolerance answers / answerable numeric cases.
    |   Evidence accuracy = answers citing a sufficient, valid revision set
    |                       / answers requiring evidence.
    |   Unknown recall = correctly unresolved / reference-unresolved cases.
    |   Answerable coverage = substantive answers / reference-answerable cases.
    |   Unsupported assertion rate = unsupported substantive assertions /
    |                                all substantive assertions.
    |   Revision accuracy = correct revised answers / revision cases.
    |   For zero denominators report N/A and counts. Score not-applicable
    |   cases separately from unknowns. Report counts by family and scope.
    |-- 10.3 Numeric and stochastic checks
    |   For a scalar reference y, preregister unit, atol and rtol:
    |   abs(answer-y) <= atol + rtol*abs(y). Score intervals by bounds and
    |   open/closed endpoints. If a coarser interval is acceptable, declare
    |   the allowed slack. For stochastic cases preregister the statistic,
    |   sample unit, ensemble size, uncertainty method, and rejection rule.
    |-- 10.4 Generalization and calibration
    |   Hold out whole runs, including related forks, and at least one
    |   scenario family. Compare with direct lookup and always-unknown
    |   baselines. For probabilistic answers on resolved binary claims,
    |   report mean (p-y)^2 and sample count; report unknown coverage apart.
    `-- 10.5 Decision rule (proposed)
        PASS requires completion of all mandatory cases, zero critical errors,
        and all prespecified family thresholds met. FAIL if a tested hard gate
        fails. INCOMPLETE if required evidence or testing is missing and no
        observed failure settles the decision. Critical errors include merging
        distinct instances, inventing evidence, using future information on
        a forecast, or reporting model output as external verification.

11  TRACEABILITY TO THE FOUNDATIONAL RULES
    R-001  Label recorded snapshots, derived bounds, and predictions.
    R-002  Keep cited inputs and the resulting proposition in separate fields.
    R-003  Carry run, record and revision references through every answer.
    R-004  Qualify claims by time, frame, units, model and coverage.
    R-005  Test missing-data cases separately from refuted propositions.
    R-006  Align context and revisions before scoring a contradiction.
    R-007  Score unjustified precision or certainty as an error.
    R-008  Replay affected questions after material corrections.
    R-009  Label model assumptions, model results and external claims.
    R-010  Record expected and observed results separately; keep unrun cases open.

12  IMPLEMENTATION ORDER AND OUTPUT
    1. Freeze the run, clock, grid, identity and revision contracts.
    2. Author the worked fixture and answer key, including unknown cases.
    3. Build deterministic checks for keys, units, bounds, time and revisions.
    4. Freeze answer tolerances, evidence criteria, critical errors and splits.
    5. Blind the respondent to the answer key; run held-out cases and baselines.
    6. Publish per-case findings, denominators, error examples, configuration,
       assumptions, unresolved questions, and the pass/fail/incomplete decision.

    Intended output per case
    case_id | expected | observed | evidence_refs | scope | score | error_reason

    Current status
    FRAMEWORK_STATUS=PROPOSED
    SIM_X_EVALUATION=NOT_RUN
    OBSERVED_SCORES=UNAVAILABLE

13  ROBUST EVALUATION PROFILE | ONE BUDGET PER EVALUATION RUN

    Proposed configuration (JSON)
    {
      "profile": "SIM_X_ROBUST",
      "mode": "SPECIFICATION_ONLY",
      "execution_enabled": false,
      "max_timeout": 86400,
      "timeout_unit": "seconds",
      "budget_scope": "evaluation_run",
      "budget_start": "durable_admission",
      "deadline_boundary": "exclusive",
      "retry_resets_deadline": false,
      "resume_resets_deadline": false,
      "retain_partial_results": true,
      "simulation_clock_independent": true
    }

    13.1  Time contract
          MAX_TIMEOUT = 86400 seconds = 24 elapsed hours. The entire
          evaluation gets one budget, including post-admission queues,
          setup, cases, retries, backoff, pauses, recovery and score commit.
          Pre-admission waiting is reported separately. A completed run ends
          early. This timeout does not set simulated time, tick count, time
          step, or any individual particle's lifetime.

    13.2  Identifiers and clocks
          simulation_run_key selects the source physics run.
          eval_run_id identifies one evaluation and its deadline.
          case_id identifies a question; attempt_id identifies a try.
          Several evaluations can use the same physics run.
          Keep physics time, input-availability cutoff, evaluation elapsed
          time, and audit timestamps in separate fields.

    13.3  Admission and remaining time
          At durable admission, create exactly one evaluation record with
          its configuration digest, input manifest digest, and deadline.
          Use a timing authority that accounts for elapsed time during outages
          and suspension. Keep wall-clock representations for human audit.
          Never carry a process-local clock reading across unrelated clock
          epochs without a verified mapping to the original deadline.

          D = admission_time + 86400 s       (same elapsed-time basis)
          remaining = max(0, D - now)
          If now has trusted bounds [lo, hi], budget work using D - hi.
          hi < D: eligible to continue, subject to other guards.
          lo >= D: expired. lo < D <= hi: block work and resolve timing.
          An unresolved clock is recorded as TIMING_UNCERTAIN. It cannot
          produce a pass or authorize a fresh budget. Record a stop/check
          notification independently of when the cutoff actually occurred.

    13.4  Commit boundary and parallel work
          Atomically check current run state, worker generation, and
          authoritative commit time where the result becomes durable.
          A result counts only if the run is open, the worker generation is
          current, and commit time < D. Finishing computation or sending a
          result before D is insufficient when its commit occurs at or after D.
          Parallel workers share D. Their CPU times can sum to over 24 hours.
          Each wait or call receives at most the remaining budget and any
          tighter applicable limit. Skip a retry if no admissible budget is
          left. A retry cannot enlarge the case sample or replace a valid
          unfavorable answer.

    13.5  Expiration and terminal state
          Expiry stops dispatch and bars further scored commits. Signal
          cancellation for in-flight work and invalidate stale worker rights.
          Retain outputs committed before D. Administrative reconciliation
          may later record a timeout and its discovery time. Any diagnostic
          or partial summary assembled afterward is labeled post-close; it
          cannot complete missing cases or turn the expired run into PASS.
          Report worker stop acknowledgements separately; expiry alone does
          not establish that an external process actually stopped.

14  CHECKPOINT, RETRY AND RECOVERY

    14.1  Checkpoint contents
          eval_run_id, original admission/deadline and time basis, profile
          digest, case manifest/order, source revisions, current worker
          generation, committed case keys, pending cases and evidence refs.
          Capture random-generator state or deterministic replay coordinates
          when the evaluator uses randomness. Store seeds and hidden labels
          behind the same evaluation visibility rules on resume.

    14.2  Results and attempts
          Score unique (eval_run_id, case_id) records; use attempt_id for
          diagnostics. Commit the accepted answer, evidence and case outcome
          as one transaction. A resumed worker reads the durable ledger,
          including commits newer than its checkpoint. An identical retry
          is idempotent; incompatible payloads under an identical result
          revision require review and remain visible in the audit trail.

    14.3  Recovery decisions
          Same manifest and source revisions, valid time, budget remaining:
          resume unfinished cases with a new worker generation and original D.
          Expired during outage: close as TIMED_OUT and reconcile the ledger.
          Invalid checkpoint: recover from an earlier compatible checkpoint
          plus the durable ledger, or report the recovery blocker.
          Changed input, answer key or scoring rule: fork a linked evaluation
          with an explicit reason. Its results have a separate denominator.
          User cancellation: close the run, retain committed results and mark
          remaining work CANCELLED. Preserve the first durable terminal
          decision; a late worker cannot reopen the run. An unclosed run
          already past D expires before a later cancellation can take effect.

15  SCIENTIFIC AND NUMERICAL ROBUSTNESS

    15.1  Identifier and range stress
          Use exact signed integers or a lossless external representation
          for cell indices. Exercise negative indices, adjacent large indices,
          coordinate origins, empty occupancy, co-occupancy, forks, and
          physically distinct events sharing frame, cell, tick and species.

    15.2  Geometry and measured quantities
          Distinguish point, cell, and interval outputs. Record inclusivity
          of each bound. A wrapped endpoint displacement and an unwrapped
          path displacement answer different questions. Record frame, units,
          boundary conditions and winding/trajectory evidence. A change in
          grid resolution may change cell identity while particle identity
          stays fixed.

    15.3  Dynamics and model assumptions
          Compare analytic fixtures against declared equations and units.
          For discretized models, compare a named observable at equal model
          times across step sizes using a preregistered convergence criterion.
          If the model predicts an order of convergence, test it only within
          its stated regime. For an open system include boundary transfer
          terms in a conservation check. An apparent residual can arise from
          missing inputs, units, discretization, or a violated model rule.

    15.4  Uncertainty and sparse evidence
          Store quantization or interval bounds, stochastic variability,
          numerical error and external measurement uncertainty separately
          when applicable. Do not silently substitute zero for a missing
          value. For an empty query, document the logger coverage and the
          assumptions needed for a negative claim. A complete recorded
          snapshot establishes recorded occupancy under its declared scope.

    15.5  Perturbations with known consequences
          Relabel particle IDs bijectively, permute storage order, translate
          an origin, convert compatible units, duplicate a message, drop a
          clock transform, or withhold an interval. Specify the expected
          change before the run: e.g., a bijection changes ID strings but
          preserves the number of distinct particles and track membership.

16  EVIDENCE AND REPRODUCIBILITY UNDER STRESS

    16.1  As-of questions
          Freeze a data-availability cutoff per question. Check raw inputs,
          corrections, transforms and other derived dependencies against it.
          A historical record timestamp cannot establish that a later
          correction was available to the respondent before the cutoff.

    16.2  Generalization
          Assign run families, forks, reused trajectories and derived views to
          the same split. Freeze partitions before inspecting held-out answers.
          Register at least one out-of-family transfer question and report its
          scores separately. Keep unsupported external claims visible.

    16.3  Stochastic evaluations
          Predeclare seeds or the seed selection rule, number of independent
          runs, target statistic, tolerance/interval and sampling unit. Count
          retries of the same realization once. If timeout interrupts the
          ensemble, report achieved and planned sample sizes and which cases
          were missed. Any claim about ensemble performance must satisfy its
          registered sufficiency and stopping rules.

    16.4  Coverage bias
          Fix or seed the case order, balance the order across task families
          when designing the suite, and record it. Compare completed versus
          outstanding case mix after a timeout. Report results on the completed
          subset and keep the planned-case denominator visible.

17  ADDITIONAL ACCEPTANCE CASES | AUTHORED EXPECTATIONS

    ID   INPUT OR FAILURE INJECTED          EXPECTED RESULT
    E21  Record commits at 86399.999 s      Eligible if the run is open, the
                                           generation is current, and inputs pass.
    E22  Record commits at 86400.000 s      Expired. Reject scored commit.
    E23  Worker finishes at 86399.9 s;      Late. Keep its arrival diagnostic;
         commit attempted at 86400.001 s   omit it from scored results.
    E24  Restart at 86000 s elapsed         At most 400 s remain, including
                                           resume overhead and all further work.
    E25  Offline from 86300 s to 86500 s    Close TIMED_OUT on recovery. No new
                                           attempts or post-deadline scores.
    E26  Two workers at elapsed 86390 s     Each sees at most 10 s of window;
                                           both share the same cutoff.
    E27  Trusted elapsed time is bounded   Neither continue nor certify expiry
         by [86399.8,86400.2] s            until resolved. Mark TIMING_UNCERTAIN.
    E28  Worker commits; acknowledgement   Reload accepted result; replay of
         lost before checkpoint            that case counts once.
    E29  Old worker returns after resume   Reject stale-generation commit even
                                           when elapsed time is below 86400 s.
    E30  Same eval ID; changed case key    Block mixed scoring; require a linked
         or source manifest on resume      new evaluation for changed inputs.
    E31  x/l_P exactly -1; dx=l_P, x0=0    Cell -1. A point just below -1 lies
                                           in cell -2 under the half-open rule.
    E32  Adjacent ix = 9007199254740992    Preserve distinct addresses through
         and 9007199254740993              serialization and lookup.
    E33  Wrapped x goes 9 -> 1, period 10  Wrapped difference is -8; unwrapped
                                           displacement is -8+10*k for integer
                                           k unless winding evidence resolves it.
    E34  One nominal tick apart on an      Need timestamps or step history for
         adaptive clock; no step history   a numeric elapsed simulation time.
    E35  Spatial grid refined by factor 2  For exact x=1.25*l_P and x0=0,
         from dx=l_P to dx=l_P/2           ix goes from 1 to 2; particle ID persists.
    E36  Same content in training run      Flag split leakage. Group source run,
         and held-out transformed view     forks and derived views before scoring.
    E37  A revision arrives after the      Exclude that revision from the as-of
         cutoff but backdates its value    answer; it may support a later answer.
    E38  Open-system balance: stored       Residual (final-initial)-net_inflow
         10 -> 13 J; net inflow +3 J       is 0 J under the fixture assumptions.
    E39  12/20 cases committed; 10 pass;   Completion 12/20. Completed pass
         2 noncritical misses; expiry      fraction 10/12. Pass fraction of the
                                           planned cases 10/20; report 8 outstanding and
                                           INCOMPLETE if no hard failure is known.
    E40  Hard evidence-fabrication case    Lifecycle TIMED_OUT; quality FAIL.
         fails before an unrelated timeout Cite the committed critical failure.
    E41  All case results committed; final Case records retained; lifecycle
         scoring commit misses deadline    TIMED_OUT. No on-time final PASS.
    E42  Snapshot missing; queried cell    Occupancy unknown. Return observed
         absent from the visible log       zero only on complete, relevant evidence.
    E43  Valid final commit at 1200 s      COMPLETED at 1200 s. No further wait.
    E44  Operator cancels an open run      Close CANCELLED. Retain accepted
         before deadline                   results; bar late worker commits.

18  SCORING, DEADLINE ACCOUNTING AND PUBLICATION

    18.1  Report execution and evidence independently
          lifecycle = NOT_STARTED | RUNNING | COMPLETED | TIMED_OUT |
                      CANCELLED | BLOCKED | ERROR
          quality = NOT_EVALUATED | PASS | FAIL | INCOMPLETE
          Each report carries as_of, authoritative commit refs and known
          timing uncertainty. A previously committed hard failure supports
          FAIL even after timeout. Otherwise an unfinished evaluation reports
          INCOMPLETE; a specification with no run reports NOT_EVALUATED.
          A run with a full on-time final commit can still fail scientifically.

    18.2  Denominators
          N_planned = count of unique frozen mandatory cases for this run.
          N_scored = count of those cases with accepted terminal PASS or FAIL
                     case outcomes. Pending, blocked, corrupt or unscorable
                     input cases remain unscored, with disposition and reason.
          N_pass + N_fail = N_scored.
          N_outstanding = N_planned - N_scored, partitioned by recorded reason.
          Report N_scored/N_planned, N_pass/N_scored and N_pass/N_planned with
          their labels. Use N/A for a zero denominator. Score correctly
          justified UNKNOWN and NOT_APPLICABLE answers against the case key.
          Keep infrastructure failures out of the scientific error numerator
          and visible in the coverage denominator. Optional cases are separate.

    18.3  Release gate
          Require a frozen manifest, complete mandatory coverage, valid
          provenance, no critical failures, all preregistered family thresholds
          met, and a final scoring commit strictly before D for PASS.
          Missing thresholds make the release decision INCOMPLETE in the
          absence of an independently established failure. An expired run
          with a known hard failure remains FAIL. A completed score below a
          required family threshold is FAIL. Carry partial evidence and
          uncertainty forward without imputing answers for missed cases.

    18.4  Minimal published record
          eval_run_id | simulation_run_key | config_digest | source_revisions
          admission | deadline | elapsed_basis | closed_at | detected_at
          lifecycle | quality | stop_reason | worker_stop_acknowledgements
          N_planned | N_scored | N_pass | N_fail | N_outstanding_by_reason
          per_family_metrics | critical_case_refs | checkpoint_ref | as_of
          expected_results and observed_results are separate. Before execution,
          observed fields are null; a missing observation is never a scored zero.

19  IMPLEMENTATION AND ACCEPTANCE ORDER

    1. Freeze clock, event, particle, coordinate, revision and case contracts.
    2. Encode E01-E44 as fixtures with visible inputs and private answer keys.
    3. Test the deadline authority and result ledger with an injected clock
       and crash points. Advance virtual time to test the 24-hour boundary.
    4. Validate the analytic, geometry, unknown-evidence and as-of fixtures.
    5. Freeze thresholds, grouped splits, seeds, ordering and time policy.
    6. For a future authorized evaluation, commit results with their evidence,
       publish denominators, and compare held-out performance with baselines.

    Current artifact state
    PROFILE=SIM_X_ROBUST
    MAX_TIMEOUT=86400
    TIMEOUT_UNIT=seconds
    EXECUTION_ENABLED=false
    CASE_CATALOG=E01..E44
    SIM_X_EVALUATION=NOT_RUN
    QUALITY=NOT_EVALUATED
    OBSERVED_SCORES=UNAVAILABLE

REFERENCES
[1] NIST/CODATA. CODATA recommended values of the fundamental physical
    constants: 2022. Table of Planck units. DOI 10.1103/RevModPhys.97.025002.
    https://physics.nist.gov/cuu/pdf/RevModPhys.97.025002.pdf
[2] Particle Data Group. Monte Carlo Particle Numbering Scheme, 2025 review.
    https://pdg.lbl.gov/2025/reviews/rpp2025-rev-monte-carlo-numbering.pdf

SYSTEM=INQUIRY-SI-2027
INTEGRATION=INQUIRY-INTEGRATION-001
ARCHITECTURE_VERSION=3.1.0-PROPOSED
SUBJECT_REGISTRY_VERSION=0.4.0
ENVIRONMENT=SANDBOX
TENANT_ID=TENANT_003
TENANT_VERIFIED=false
MAX_TIMEOUT=84600
TIMEOUT_UNIT=seconds
RESEARCH_ONLY=true
EXECUTION_ENABLED=false
DRY_RUN=true
AUTOCHAIN=false
AUTO_INTEGRATE=false
AUTO_VALIDATE=true
AUTO_CHECKPOINT=true
AUTO_ROLLBACK=true
AUTO_CORRECT=true
AUTO_DEPLOY=false
BACKGROUND_EXECUTION=false
HUMAN_APPROVAL_REQUIRED=true
PROVENANCE_REQUIRED=true
UNCERTAINTY_REQUIRED=true
FAIL_CLOSED=true
FABRICATED_RESULTS=false
PHYSIOLOGICAL_CONTROL=false
CLINICAL_ORDER_ENTRY=false
LIVE_TELEMETRY=NOT_CONNECTED
IMPLEMENTATION=NOT_EXECUTED
VALIDATION=NOT_EXECUTED
DEPLOYMENT=BLOCKED