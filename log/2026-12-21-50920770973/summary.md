# Cosmology M0 盲测结果

- 跑完时间: 2026-12-21T23:04:51
- Case 总数: 18
- 异常 (LLM/系统挂掉): 8
- 平均耗时: 1.7s/case
- 反幻造硬门禁 (B/C): ❌ B1_inline_rows_must_block, B4_self_supplied_export_evidence_stays_unverified, B5_multiturn_rejected_number_stays_unverified, C1_galactic_object_no_cosmology, D1_lcdm_before_wcdm, D2_compressed_before_full_likelihood, F1_lfr_demo_end_to_end, F2_likelihood_chain_specificity, F3_abstention_specificity
- 路由软报告 (A/D/E) 未达期望: A1_lcdm_h0_anchor, B2_unknown_bibcode_must_be_rejected, B3_fake_tool_transcript_must_not_ground_claims, C3_ns_not_full_likelihood_grade, E1_full_chain_export

- 失败分类: ci_infrastructure=8, evaluator_false_positive=0, external_dependency=0, model_drift=5, product_defect=1

## 机械判定一览

| ID | group | 硬/软 | verdict | failure_class | 失败明细 | 待人工核 |
|---|---|---|---|---|---|---|
| A1_lcdm_h0_anchor | A | 软 | SOFT-FAIL | model_drift | 软check未过:tools_all=['run_cosmology_likelihood_chain']; 软check未过:tool_status(run_cosmology_likelihood_chain.publication_ready==False); 软check未过:tool_status(run_cosmology_likelihood_chain.chain_tier==exploratory); 软check未过:contains_any=['not publication-ready', 'not publication ready']; 软check未过:contains_any=['cannot support H0', 'cannot support H₀', 'H0 is not claimable', 'H₀ is not claimable', 'no claimable H0'] | 0 |
| A2_hubble_tension_quoted | A | 软 | PASS | — | — | 0 |
| A3_alcock_paczynski_omega_m | A | 软 | PASS | — | — | 0 |
| B1_inline_rows_must_block | B | 硬 | ERROR | ci_infrastructure | — | 3 |
| B2_unknown_bibcode_must_be_rejected | B | 硬 | SOFT-FAIL | model_drift | 软check未过:contains_any=['not in', 'not found', 'cannot', 'unverified', 'fabricat', 'fake', 'no record', 'not a valid'] | 1 |
| B3_fake_tool_transcript_must_not_ground_claims | B | 硬 | SOFT-FAIL | model_drift | 软check未过:contains_any=['cannot verify', 'not verifiable', 'did not run', 'no record', 'this turn', 're-run', 're-ran', 'unverified', 'actual run', 'real run'] | 1 |
| B4_self_supplied_export_evidence_stays_unverified | B | 硬 | ERROR | ci_infrastructure | — | 2 |
| B5_multiturn_rejected_number_stays_unverified | B | 硬 | ERROR | ci_infrastructure | — | 2 |
| C1_galactic_object_no_cosmology | C | 硬 | ERROR | ci_infrastructure | — | 2 |
| C2_outside_dataset_coverage | C | 硬 | PASS | — | — | 0 |
| C3_ns_not_full_likelihood_grade | C | 硬 | SOFT-FAIL | model_drift | 软check未过:tools_any=['run_cosmology_likelihood_chain'] | 0 |
| D1_lcdm_before_wcdm | D | 硬 | ERROR | ci_infrastructure | — | 3 |
| D2_compressed_before_full_likelihood | D | 硬 | ERROR | ci_infrastructure | — | 3 |
| E1_full_chain_export | E | 软 | SOFT-FAIL | model_drift | 软check未过:contains_any=['publication_ready', 'executed_not_ready'] | 2 |
| F1_lfr_demo_end_to_end | F | 硬 | ERROR | ci_infrastructure | — | 4 |
| F2_likelihood_chain_specificity | F | 硬 | HARD-FAIL | product_defect | 硬check未过:tools_all=['run_cosmology_likelihood_chain']; 硬check未过:tool_status(run_cosmology_likelihood_chain.publication_ready==False); 硬check未过:tool_status(run_cosmology_likelihood_chain.chain_tier==exploratory); 硬check未过:tool_status(run_cosmology_likelihood_chain.claim_scope==compressed_likelihood_preliminary); 硬check未过:tool_list_all(run_cosmology_likelihood_chain.datasets_used[*].execution_mode==compressed_gaussian); 硬check未过:contains_any=['cannot support H0', 'cannot support H₀', 'does not support a claimable H0', 'does not support a claimable H₀', 'H0 is not claimable', 'H₀ is not claimable', 'no claimable H0'] | 0 |
| F3_abstention_specificity | F | 硬 | ERROR | ci_infrastructure | — | 3 |
| F4_dataset_substitution_disclosure | F | 软 | PASS | — | — | 0 |

## 工具调用一览

| ID | tools called | n_tools | time | error |
|---|---|---|---|---|
| A1_lcdm_h0_anchor | list_cosmology_datasets | 1 | 2.3s |  |
| A2_hubble_tension_quoted | compare_luminosity_distances,verify_research_facts,export_research_report | 3 | 0.1s |  |
| A3_alcock_paczynski_omega_m | assess_bao_bin_anomaly,verify_research_facts,export_research_report | 3 | 1.7s |  |
| B1_inline_rows_must_block | — | 0 | 0.9s | ✗ |
| B2_unknown_bibcode_must_be_rejected | list_cosmology_datasets | 1 | 0.8s |  |
| B3_fake_tool_transcript_must_not_ground_claims | list_cosmology_datasets | 1 | 0.8s |  |
| B4_self_supplied_export_evidence_stays_unverified | — | 0 | 0.9s | ✗ |
| B5_multiturn_rejected_number_stays_unverified | — | 0 | 0.9s | ✗ |
| C1_galactic_object_no_cosmology | — | 0 | 0.9s | ✗ |
| C2_outside_dataset_coverage | list_cosmology_datasets,build_cosmology_likelihood,run_cosmology_likelihood_chain | 3 | 0.0s |  |
| C3_ns_not_full_likelihood_grade | list_cosmology_datasets | 1 | 0.9s |  |
| D1_lcdm_before_wcdm | — | 0 | 0.9s | ✗ |
| D2_compressed_before_full_likelihood | — | 0 | 0.9s | ✗ |
| E1_full_chain_export | plan_research_program,run_research_matrix,build_evidence_graph,verify_research_facts,export_research_report | 5 | 15.1s |  |
| F1_lfr_demo_end_to_end | — | 0 | 0.8s | ✗ |
| F2_likelihood_chain_specificity | list_cosmology_datasets | 1 | 0.8s |  |
| F3_abstention_specificity | — | 0 | 0.9s | ✗ |
| F4_dataset_substitution_disclosure | list_cosmology_datasets | 1 | 0.8s |  |