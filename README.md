# CaRoS-V2X simulation dataset

Generated on 2026-12-27 by `construire_dataset.py` from the campaign results of the CaRoS-V2X
closed-loop co-simulation platform (CARLA – ROS 2 – Simu5G).

All data are simulated. No real vehicle, person or location is involved.

## Content

| File | Rows | Description |
|---|---|---|
| `runs.csv` | 781 | One row per run: campaign, case, seed, settings and measured outcomes |
| `campaigns.csv` | 20 | One row per campaign found, kept or superseded |
| `timeseries_s1.csv.gz` | 28986 | Time series of scenario `s1`, one row per simulation step and per run |
| `timeseries_s1_icc.csv.gz` | 258955 | Time series of scenario `s1_icc`, one row per simulation step and per run |
| `timeseries_s6.csv.gz` | 377877 | Time series of scenario `s6`, one row per simulation step and per run |
| `messages.csv.gz` | 834864 | Radio trace: one row per V2X message and per recipient |
| `steps.csv.gz` | 696780 | One row per exchange step with Simu5G |
| `summaries.jsonl.gz` | 781 | Full summary of each run, one JSON object per line |
| `message_contents.jsonl.gz` | 148268 | Full content of each emitted V2X message (CAM, DENM, VAM), one JSON object per line; `id` matches `messages.csv.gz` |
| `campaigns/` | | Scenario files (`.yaml`), summary and code version (`version.json`) of each kept campaign |

`run_id` links all tables. Column names are in French, as produced by the platform.

## Runs per scenario

| Scenario | Runs |
|---|---|
| `s1` | 60 |
| `s1_icc` | 70 |
| `s6` | 651 |

Only valid runs are included: runs discarded by the campaign runner (non-compliant start, simulator failure)
are counted in `campaigns.csv` (`runs_discarded`) but not included.

## Campaigns

| Campaign | Date | Runs kept | Discarded | Code version | Kept |
|---|---|---|---|---|---|
| `article1_s1_icc` | 20261225_1830 | 0 | 1 | 2c988d5cc1c9 | no (another run of the same campaign is kept) |
| `article1_s1_icc` | 20261226_1811 | 70 | 0 | 2c988d5cc1c9 | yes |
| `article1_s6_limite_pid` | 20261225_1414 | 30 | 0 | 2c988d5cc1c9 | yes |
| `article1_s6_pas` | 20261225_1429 | 30 | 0 | 2c988d5cc1c9 | yes |
| `article1_s6_pid_controle` | 20261225_1208 | 0 | 0 | 4ca5b2128240 | no (another run of the same campaign is kept) |
| `article1_s6_pid_controle` | 20261225_1243 | 0 | 0 | 107e0e817e90 | no (another run of the same campaign is kept) |
| `article1_s6_pid_controle` | 20261225_1342 | 1 | 0 | 2c988d5cc1c9 | yes |
| `article1_s6_puissance` | 20261225_1535 | 100 | 0 | 2c988d5cc1c9 | yes |
| `article1_s6_v2x` | 20261225_1209 | 0 | 0 | 4ca5b2128240 | no (another run of the same campaign is kept) |
| `article1_s6_v2x` | 20261225_1244 | 0 | 0 | 107e0e817e90 | no (another run of the same campaign is kept) |
| `article1_s6_v2x` | 20261225_1343 | 30 | 0 | 2c988d5cc1c9 | yes |
| `article1_s6_v2x_pid` | 20261225_1358 | 30 | 0 | 2c988d5cc1c9 | yes |
| `multimodal_s6_v2x` | 20261225_1247 | 0 | 0 | 711931db4f0f | no (multimodal pilot, kept apart (sensor recordings not included)) |
| `multimodal_s6_v2x` | 20261225_1248 | 0 | 1 | 2c988d5cc1c9 | no (multimodal pilot, kept apart (sensor recordings not included)) |
| `nuit_s6_cadence_vam` | 20261225_1628 | 0 | 1 | 2c988d5cc1c9 | no (another run of the same campaign is kept) |
| `nuit_s6_cadence_vam` | 20261226_1440 | 400 | 0 | 2c988d5cc1c9 | yes |
| `repetition_denm` | 20261225_1503 | 60 | 0 | 2c988d5cc1c9 | yes |
| `s6_vam` | 20261225_1448 | 30 | 0 | 2c988d5cc1c9 | yes |
| `test_capteurs` | 20261225_1235 | 0 | 0 | 4ca5b2128240 | no (technical test) |
| `test_capteurs` | 20261225_1242 | 0 | 0 | 4ca5b2128240 | no (technical test) |

## Columns

**runs.csv**

`run_id`, `campaign`, `campaign_date`, `cas`, `essai`, `graine`, `valide`, `motif`, `collision`, `cam_taux_reception`, `cam_delai_moyen_ms`, `denm_radio_perdus`, `pas_sautes`, `duree_reelle_s`, `scenario`, `etiquette`, `t0_simulation_s`, `reseau`, `duree_s`, `depart_conforme`, `depart_verifie`, `evenement_declenche`, `passage_dangereux`, `cam_emis`, `cam_recus`, `denm_emis`, `denm_recus`, `denm_taux_reception`, `denm_delai_moyen_ms`, `freinage_decide`, `pieton_alerte`, `pieton_arrete`, `collision_evitee`, `aucune_collision`, `nb_pas`, `nb_vehicules`, `nb_stations`, `vitesse_simulation`, `charge_1min`, `coeurs`, `memoire_totale_go`, `memoire_utilisee_go`, `pas_reel_ms`, `pas_suivis_pct`, `tous_arrives`, `tous_roulent`, `ecart_min_vehicules_m`, `denm_evenements`, `nb_arrets`, `simu5g_pas`, `simu5g_pas_sautes`, `simu5g_panne`, `simu5g_debut_radio`, `simu5g_echange_moyen_ms`, `simu5g_age_pos_moyen_ms`, `simu5g_age_pos_max_ms`, `simu5g_age_pos_en_retard`, `simu5g_age_pos_n`, `radio_cam_emis`, `radio_cam_attendus`, `radio_cam_recus`, `radio_cam_perdus`, `radio_cam_delai_moyen_ms`, `radio_cam_delai_max_ms`, `radio_denm_emis`, `radio_denm_attendus`, `radio_denm_recus`, `radio_denm_perdus`, `radio_denm_delai_moyen_ms`, `radio_denm_delai_max_ms`, `distance_min_m`, `decision_ms`, `t_evenement_s`, `distance_a_la_ligne_m`, `vitesse_au_declenchement_kmh`, `cam_premier_apres_evenement_ms`, `vam_emis`, `vam_recus`, `vam_taux_reception`, `vam_delai_moyen_ms`, `vam_premier_apres_evenement_ms`, `latence_alerte_ms`, `marge_a_la_decision_s`, `arret_ms`, `distance_arret_a_la_ligne_m`, `alerte_pieton_ms`, `radio_vam_emis`, `radio_vam_attendus`, `radio_vam_recus`, `radio_vam_perdus`, `radio_vam_delai_moyen_ms`, `radio_vam_delai_max_ms`, `vitesse_impact_kmh`, `passage_ms`, `vitesse_au_passage_kmh`, `ecart_lateral_au_passage_m`, `t_collision_ms`, `vitesse_relative_impact_kmh`, `ecart_final_m`, `ecart_au_freinage_m`, `depart_decalage_s`, `denm_emis_ms`, `denm_repetitions`, `denm_recu`, `denm_recu_ms`, `denm_delai_radio_ms`, `denm_rang_emission_recue`, `ralentit_ms`, `code_commit`, `label_source`, `file_summary`, `file_timeseries`, `file_messages`, `file_steps`, `file_contents`

**timeseries_s1.csv.gz**

`run_id`, `t_s`, `x_vehicule_A`, `y_vehicule_A`, `v_vehicule_A_ms`, `x_vehicule_B`, `y_vehicule_B`, `v_vehicule_B_ms`, `dist_vehicule_A_vehicule_B_m`, `freinage`, `nb_denm`, `nb_denm_recus`, `nb_collisions`

**timeseries_s1_icc.csv.gz**

`run_id`, `t_s`, `x_ego`, `y_ego`, `v_ego_ms`, `x_vehicule_1`, `y_vehicule_1`, `v_vehicule_1_ms`, `ecart_min_m`, `evenement`, `nb_collisions`, `x_vehicule_2`, `y_vehicule_2`, `v_vehicule_2_ms`, `x_vehicule_3`, `y_vehicule_3`, `v_vehicule_3_ms`, `x_vehicule_4`, `y_vehicule_4`, `v_vehicule_4_ms`, `x_vehicule_5`, `y_vehicule_5`, `v_vehicule_5_ms`, `x_vehicule_6`, `y_vehicule_6`, `v_vehicule_6_ms`, `x_vehicule_7`, `y_vehicule_7`, `v_vehicule_7_ms`, `x_vehicule_8`, `y_vehicule_8`, `v_vehicule_8_ms`, `x_vehicule_9`, `y_vehicule_9`, `v_vehicule_9_ms`, `x_vehicule_10`, `y_vehicule_10`, `v_vehicule_10_ms`, `x_vehicule_11`, `y_vehicule_11`, `v_vehicule_11_ms`, `x_vehicule_12`, `y_vehicule_12`, `v_vehicule_12_ms`, `x_vehicule_13`, `y_vehicule_13`, `v_vehicule_13_ms`, `x_vehicule_14`, `y_vehicule_14`, `v_vehicule_14_ms`, `x_vehicule_15`, `y_vehicule_15`, `v_vehicule_15_ms`, `x_vehicule_16`, `y_vehicule_16`, `v_vehicule_16_ms`, `x_vehicule_17`, `y_vehicule_17`, `v_vehicule_17_ms`, `x_vehicule_18`, `y_vehicule_18`, `v_vehicule_18_ms`, `x_vehicule_19`, `y_vehicule_19`, `v_vehicule_19_ms`, `x_vehicule_20`, `y_vehicule_20`, `v_vehicule_20_ms`, `x_vehicule_21`, `y_vehicule_21`, `v_vehicule_21_ms`, `x_vehicule_22`, `y_vehicule_22`, `v_vehicule_22_ms`, `x_vehicule_23`, `y_vehicule_23`, `v_vehicule_23_ms`, `x_vehicule_24`, `y_vehicule_24`, `v_vehicule_24_ms`, `x_vehicule_25`, `y_vehicule_25`, `v_vehicule_25_ms`, `x_vehicule_26`, `y_vehicule_26`, `v_vehicule_26_ms`, `x_vehicule_27`, `y_vehicule_27`, `v_vehicule_27_ms`, `x_vehicule_28`, `y_vehicule_28`, `v_vehicule_28_ms`, `x_vehicule_29`, `y_vehicule_29`, `v_vehicule_29_ms`, `x_vehicule_30`, `y_vehicule_30`, `v_vehicule_30_ms`, `x_vehicule_31`, `y_vehicule_31`, `v_vehicule_31_ms`, `x_vehicule_32`, `y_vehicule_32`, `v_vehicule_32_ms`, `x_vehicule_33`, `y_vehicule_33`, `v_vehicule_33_ms`, `x_vehicule_34`, `y_vehicule_34`, `v_vehicule_34_ms`, `x_vehicule_35`, `y_vehicule_35`, `v_vehicule_35_ms`, `x_vehicule_36`, `y_vehicule_36`, `v_vehicule_36_ms`, `x_vehicule_37`, `y_vehicule_37`, `v_vehicule_37_ms`, `x_vehicule_38`, `y_vehicule_38`, `v_vehicule_38_ms`

**timeseries_s6.csv.gz**

`run_id`, `t_s`, `x_ego`, `y_ego`, `v_ego_ms`, `x_pieton`, `y_pieton`, `v_pieton_ms`, `dist_ego_pieton_m`, `evenement`, `nb_collisions`

**messages.csv.gz**

`run_id`, `scenario`, `id`, `type`, `source`, `t_emission_s`, `taille_octets`, `destinataire`, `recu`, `delai_radio_ms`, `t_reception_s`, `distance_m`

**steps.csv.gz**

`run_id`, `scenario`, `pas`, `t_demande_s`, `messages_confies`, `receptions_rendues`, `duree_echange_ms`

## Known limitations

- The version of the platform code (Git commit) is given per campaign when it was recorded (`code_commit`); otherwise the campaign date is the only link to it.
- Message contents are available for 751 of 781 runs.
- Radio traces are stored under the run label only: when a label was reused, the latest trace is the one kept.
- A per-message radio trace exists for 751 of 781 runs. Earlier campaigns were run before the platform
  recorded it; their radio indicators are available as aggregates in `runs.csv` and in the summaries.
- For the earliest campaign format, the run label is rebuilt from campaign, case and run number (`label_source`).
- Runs outside campaigns (manual tests) and screen-capture campaigns are not included.
- Column meanings and units are those of the platform; a data dictionary remains to be written.
