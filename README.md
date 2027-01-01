# CaRoS-V2X simulation dataset

**Version 3.1** — generated on 2026-12-27 by `construire_dataset.py` (script of the CaRoS-V2X platform,
not included here) from the campaign results of the CaRoS-V2X closed-loop co-simulation platform
(CARLA – ROS 2 – Simu5G).

All data are simulated. No real vehicle, person or location is involved.

Version 3.1 contains the same runs and the same values as version 3. Only the scenario and campaign
identifiers were renamed, so that each campaign name starts with its scenario.

- **Author:** Naila Bouchemal, LyRIDS, ECE Engineering School, Paris, France — ORCID [0000-0001-8294-9276](https://orcid.org/0000-0001-8294-9276)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)
- **DOI (all versions):** [10.5281/zenodo.25873424](https://doi.org/10.5281/zenodo.25873424)
- **How to cite:** Bouchemal, N. (2027). *CaRoS-V2X simulation dataset* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25873424 — see also [`CITATION.cff`](CITATION.cff)
- **Column meanings and units:** see [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md)

## Platform and scenarios

The platform couples three simulators in closed loop: CARLA (vehicles, pedestrians, sensors, map),
ROS 2 (one ETSI ITS station per actor, decision and control applications) and Simu5G on OMNeT++
(radio link). What a station receives over the radio changes what the vehicle does.

All runs use the CARLA map `Town01`. The simulation step is 50 ms, except in the campaign
`s6_pas`, which compares 50, 20 and 10 ms.

| Scenario | Name | Actors | What happens |
|---|---|---|---|
| `s1` | Emergency Brake Warning | `vehicule_A` (emitter), `vehicule_B` (follower), 50 km/h | A brakes hard and sends a DENM; B brakes when it receives it |
| `s1_dense` | Emergency Brake Warning, dense traffic | `ego` at 30 km/h and 1 to 38 other vehicles, 180 s | All vehicles send CAM (400 bytes) and DENM (500 bytes); load and radio quality are varied |
| `s6` | Vulnerable road user protection | `ego` at 50 km/h, one pedestrian (`pieton`) | The pedestrian crosses ahead of the vehicle and sends VAM (300 bytes); the vehicle decides to brake from the VAM it receives |

Software versions: CARLA 0.9.16 with its ROS bridge, ROS 2 Humble and Python 3.10 (Ubuntu 22.04
under WSL 2, on a Windows 11 host), OMNeT++ 6.3.0, INET 4.5.4 and Simu5G 1.4.1. The exact scenario
settings of every case are in `campaigns/` (`.yaml`).

What each kept campaign varies:

| Campaign | Scenario | Varied setting (cases) |
|---|---|---|
| `s1_dense` | `s1_dense` | Number of other vehicles (1, 4, 9, 19, 38) and channel quality (CQI 4, 7, 10, adaptive) |
| `s1_repetition_denm` | `s1` | DENM repetition: none, every 1 s, every 100 ms |
| `s6_v2x`, `s6_vam` | `s6` | Without V2X, VAM on the default radio, VAM on a degraded radio |
| `s6_v2x_pid` | `s6` | Same three cases, braking applied through the speed controller (PID) |
| `s6_limite_pid` | `s6` | Degraded radio, braking through the speed controller |
| `s6_pid_controle` | `s6` | Single control run on the default radio |
| `s6_puissance` | `s6` | Transmit power: 26, 18, 14, 7 and 4 dBm |
| `s6_pas` | `s6` | Simulation step: 50, 20 and 10 ms |
| `s6_cadence_vam` | `s6` | VAM period (1 s, 500 ms, 200 ms, 100 ms) on a degraded radio, and 1 s on the default radio |

## Content

| File | Rows | Description |
|---|---|---|
| `runs.csv` | 781 | One row per run: campaign, case, seed, settings and measured outcomes |
| `campaigns.csv` | 20 | One row per campaign found, kept or superseded |
| `timeseries_s1.csv.gz` | 28986 | Time series of scenario `s1`, one row per simulation step and per run |
| `timeseries_s1_dense.csv.gz` | 258955 | Time series of scenario `s1_dense`, one row per simulation step and per run |
| `timeseries_s6.csv.gz` | 377877 | Time series of scenario `s6`, one row per simulation step and per run |
| `messages.csv.gz` | 834864 | Radio trace: one row per V2X message and per recipient |
| `steps.csv.gz` | 696780 | One row per exchange step with Simu5G |
| `summaries.jsonl.gz` | 781 | Full summary of each run, one JSON object per line |
| `message_contents.jsonl.gz` | 148268 | Full content of each emitted V2X message (CAM, DENM, VAM), one JSON object per line; `id` matches `messages.csv.gz` |
| `campaigns/` | | Scenario files (`.yaml`), summary and code version (`version.json`) of each kept campaign |

`run_id` links all tables. Column names are in French, as produced by the platform; their meaning
and units are given in English in [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md).

## Runs per scenario

| Scenario | Runs |
|---|---|
| `s1` | 60 |
| `s1_dense` | 70 |
| `s6` | 651 |

Only valid runs are included: runs discarded by the campaign runner (non-compliant start, simulator failure)
are counted in `campaigns.csv` (`runs_discarded`) but not included.

## Campaigns

| Campaign | Date | Runs kept | Discarded | Code version | Kept |
|---|---|---|---|---|---|
| `s1_dense` | 20261225_1830 | 0 | 1 | 2c988d5cc1c9 | no (another run of the same campaign is kept) |
| `s1_dense` | 20261226_1811 | 70 | 0 | 2c988d5cc1c9 | yes |
| `s6_limite_pid` | 20261225_1414 | 30 | 0 | 2c988d5cc1c9 | yes |
| `s6_pas` | 20261225_1429 | 30 | 0 | 2c988d5cc1c9 | yes |
| `s6_pid_controle` | 20261225_1208 | 0 | 0 | 4ca5b2128240 | no (another run of the same campaign is kept) |
| `s6_pid_controle` | 20261225_1243 | 0 | 0 | 107e0e817e90 | no (another run of the same campaign is kept) |
| `s6_pid_controle` | 20261225_1342 | 1 | 0 | 2c988d5cc1c9 | yes |
| `s6_puissance` | 20261225_1535 | 100 | 0 | 2c988d5cc1c9 | yes |
| `s6_v2x` | 20261225_1209 | 0 | 0 | 4ca5b2128240 | no (another run of the same campaign is kept) |
| `s6_v2x` | 20261225_1244 | 0 | 0 | 107e0e817e90 | no (another run of the same campaign is kept) |
| `s6_v2x` | 20261225_1343 | 30 | 0 | 2c988d5cc1c9 | yes |
| `s6_v2x_pid` | 20261225_1358 | 30 | 0 | 2c988d5cc1c9 | yes |
| `multimodal_s6_v2x` | 20261225_1247 | 0 | 0 | 711931db4f0f | no (multimodal pilot, kept apart (sensor recordings not included)) |
| `multimodal_s6_v2x` | 20261225_1248 | 0 | 1 | 2c988d5cc1c9 | no (multimodal pilot, kept apart (sensor recordings not included)) |
| `s6_cadence_vam` | 20261225_1628 | 0 | 1 | 2c988d5cc1c9 | no (another run of the same campaign is kept) |
| `s6_cadence_vam` | 20261226_1440 | 400 | 0 | 2c988d5cc1c9 | yes |
| `s1_repetition_denm` | 20261225_1503 | 60 | 0 | 2c988d5cc1c9 | yes |
| `s6_vam` | 20261225_1448 | 30 | 0 | 2c988d5cc1c9 | yes |
| `test_capteurs` | 20261225_1235 | 0 | 0 | 4ca5b2128240 | no (technical test) |
| `test_capteurs` | 20261225_1242 | 0 | 0 | 4ca5b2128240 | no (technical test) |

## Columns

**runs.csv**

`run_id`, `campaign`, `campaign_date`, `cas`, `essai`, `graine`, `valide`, `motif`, `collision`, `cam_taux_reception`, `cam_delai_moyen_ms`, `denm_radio_perdus`, `pas_sautes`, `duree_reelle_s`, `scenario`, `etiquette`, `t0_simulation_s`, `reseau`, `duree_s`, `depart_conforme`, `depart_verifie`, `evenement_declenche`, `passage_dangereux`, `cam_emis`, `cam_recus`, `denm_emis`, `denm_recus`, `denm_taux_reception`, `denm_delai_moyen_ms`, `freinage_decide`, `pieton_alerte`, `pieton_arrete`, `collision_evitee`, `aucune_collision`, `nb_pas`, `nb_vehicules`, `nb_stations`, `vitesse_simulation`, `charge_1min`, `coeurs`, `memoire_totale_go`, `memoire_utilisee_go`, `pas_reel_ms`, `pas_suivis_pct`, `tous_arrives`, `tous_roulent`, `ecart_min_vehicules_m`, `denm_evenements`, `nb_arrets`, `simu5g_pas`, `simu5g_pas_sautes`, `simu5g_panne`, `simu5g_debut_radio`, `simu5g_echange_moyen_ms`, `simu5g_age_pos_moyen_ms`, `simu5g_age_pos_max_ms`, `simu5g_age_pos_en_retard`, `simu5g_age_pos_n`, `radio_cam_emis`, `radio_cam_attendus`, `radio_cam_recus`, `radio_cam_perdus`, `radio_cam_delai_moyen_ms`, `radio_cam_delai_max_ms`, `radio_denm_emis`, `radio_denm_attendus`, `radio_denm_recus`, `radio_denm_perdus`, `radio_denm_delai_moyen_ms`, `radio_denm_delai_max_ms`, `distance_min_m`, `decision_ms`, `t_evenement_s`, `distance_a_la_ligne_m`, `vitesse_au_declenchement_kmh`, `cam_premier_apres_evenement_ms`, `vam_emis`, `vam_recus`, `vam_taux_reception`, `vam_delai_moyen_ms`, `vam_premier_apres_evenement_ms`, `latence_alerte_ms`, `marge_a_la_decision_s`, `arret_ms`, `distance_arret_a_la_ligne_m`, `alerte_pieton_ms`, `radio_vam_emis`, `radio_vam_attendus`, `radio_vam_recus`, `radio_vam_perdus`, `radio_vam_delai_moyen_ms`, `radio_vam_delai_max_ms`, `vitesse_impact_kmh`, `passage_ms`, `vitesse_au_passage_kmh`, `ecart_lateral_au_passage_m`, `t_collision_ms`, `vitesse_relative_impact_kmh`, `ecart_final_m`, `ecart_au_freinage_m`, `depart_decalage_s`, `denm_emis_ms`, `denm_repetitions`, `denm_recu`, `denm_recu_ms`, `denm_delai_radio_ms`, `denm_rang_emission_recue`, `ralentit_ms`, `code_commit`, `label_source`, `file_summary`, `file_timeseries`, `file_messages`, `file_steps`, `file_contents`

**timeseries_s1.csv.gz**

`run_id`, `t_s`, `x_vehicule_A`, `y_vehicule_A`, `v_vehicule_A_ms`, `x_vehicule_B`, `y_vehicule_B`, `v_vehicule_B_ms`, `dist_vehicule_A_vehicule_B_m`, `freinage`, `nb_denm`, `nb_denm_recus`, `nb_collisions`

**timeseries_s1_dense.csv.gz**

`run_id`, `t_s`, `x_ego`, `y_ego`, `v_ego_ms`, `x_vehicule_1`, `y_vehicule_1`, `v_vehicule_1_ms`, `ecart_min_m`, `evenement`, `nb_collisions`, `x_vehicule_2`, `y_vehicule_2`, `v_vehicule_2_ms`, `x_vehicule_3`, `y_vehicule_3`, `v_vehicule_3_ms`, `x_vehicule_4`, `y_vehicule_4`, `v_vehicule_4_ms`, `x_vehicule_5`, `y_vehicule_5`, `v_vehicule_5_ms`, `x_vehicule_6`, `y_vehicule_6`, `v_vehicule_6_ms`, `x_vehicule_7`, `y_vehicule_7`, `v_vehicule_7_ms`, `x_vehicule_8`, `y_vehicule_8`, `v_vehicule_8_ms`, `x_vehicule_9`, `y_vehicule_9`, `v_vehicule_9_ms`, `x_vehicule_10`, `y_vehicule_10`, `v_vehicule_10_ms`, `x_vehicule_11`, `y_vehicule_11`, `v_vehicule_11_ms`, `x_vehicule_12`, `y_vehicule_12`, `v_vehicule_12_ms`, `x_vehicule_13`, `y_vehicule_13`, `v_vehicule_13_ms`, `x_vehicule_14`, `y_vehicule_14`, `v_vehicule_14_ms`, `x_vehicule_15`, `y_vehicule_15`, `v_vehicule_15_ms`, `x_vehicule_16`, `y_vehicule_16`, `v_vehicule_16_ms`, `x_vehicule_17`, `y_vehicule_17`, `v_vehicule_17_ms`, `x_vehicule_18`, `y_vehicule_18`, `v_vehicule_18_ms`, `x_vehicule_19`, `y_vehicule_19`, `v_vehicule_19_ms`, `x_vehicule_20`, `y_vehicule_20`, `v_vehicule_20_ms`, `x_vehicule_21`, `y_vehicule_21`, `v_vehicule_21_ms`, `x_vehicule_22`, `y_vehicule_22`, `v_vehicule_22_ms`, `x_vehicule_23`, `y_vehicule_23`, `v_vehicule_23_ms`, `x_vehicule_24`, `y_vehicule_24`, `v_vehicule_24_ms`, `x_vehicule_25`, `y_vehicule_25`, `v_vehicule_25_ms`, `x_vehicule_26`, `y_vehicule_26`, `v_vehicule_26_ms`, `x_vehicule_27`, `y_vehicule_27`, `v_vehicule_27_ms`, `x_vehicule_28`, `y_vehicule_28`, `v_vehicule_28_ms`, `x_vehicule_29`, `y_vehicule_29`, `v_vehicule_29_ms`, `x_vehicule_30`, `y_vehicule_30`, `v_vehicule_30_ms`, `x_vehicule_31`, `y_vehicule_31`, `v_vehicule_31_ms`, `x_vehicule_32`, `y_vehicule_32`, `v_vehicule_32_ms`, `x_vehicule_33`, `y_vehicule_33`, `v_vehicule_33_ms`, `x_vehicule_34`, `y_vehicule_34`, `v_vehicule_34_ms`, `x_vehicule_35`, `y_vehicule_35`, `v_vehicule_35_ms`, `x_vehicule_36`, `y_vehicule_36`, `v_vehicule_36_ms`, `x_vehicule_37`, `y_vehicule_37`, `v_vehicule_37_ms`, `x_vehicule_38`, `y_vehicule_38`, `v_vehicule_38_ms`

**timeseries_s6.csv.gz**

`run_id`, `t_s`, `x_ego`, `y_ego`, `v_ego_ms`, `x_pieton`, `y_pieton`, `v_pieton_ms`, `dist_ego_pieton_m`, `evenement`, `nb_collisions`

**messages.csv.gz**

`run_id`, `scenario`, `id`, `type`, `source`, `t_emission_s`, `taille_octets`, `destinataire`, `recu`, `delai_radio_ms`, `t_reception_s`, `distance_m`

**steps.csv.gz**

`run_id`, `scenario`, `pas`, `t_demande_s`, `messages_confies`, `receptions_rendues`, `duree_echange_ms`

## Known limitations

- The platform code is identified by its Git commit (`code_commit`, the same for all 781 runs). This
  commit belongs to the CaRoS-V2X platform repository, which is not public yet.
- Message contents and the per-message radio trace are available for 751 of 781 runs. The other 30
  are the reference runs without V2X (`reseau` = `aucun`, case `sans_v2x` of the campaigns
  `s6_v2x`, `s6_v2x_pid` and `s6_vam`): no message is exchanged in these runs.
- Radio traces are stored under the run label only: when a label was reused, the latest trace is the one kept.
- For the 60 runs of the campaign `s1_repetition_denm`, the run label is rebuilt from campaign, case and
  run number (`label_source`).
- Two columns of `runs.csv` are empty for all runs, because only valid runs are included: `motif`
  (reason for discarding a run) and `simu5g_panne` (Simu5G failure).
- Latitudes and longitudes in the message contents come from the synthetic georeference of the CARLA
  map (values close to zero). They are not real-world positions.
- Runs outside campaigns (manual tests) and screen-capture campaigns are not included.
- Sensor recordings (multimodal pilot) are not included.
