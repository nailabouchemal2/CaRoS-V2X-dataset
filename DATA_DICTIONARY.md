# CaRoS-V2X simulation dataset — data dictionary

Column names are in French, as produced by the platform. This file gives their meaning in English.

Conventions:

- Suffixes give the unit: `_s` seconds, `_ms` milliseconds, `_m` metres, `_ms` after a speed name (`v_..._ms`) metres per second, `_kmh` km/h, `_octets` bytes, `_pct` percent, `_go` gigabytes.
- `taux` columns are percentages (0 to 100).
- Unless stated otherwise, times in `_ms` are counted from the scenario event (`t_evenement_s`), and times in `_s` are simulation time since the start of the run.
- An empty cell means "not applicable to this scenario" or "did not happen in this run" (for example no collision).
- The column **Scen.** lists the scenarios in which the column is filled: `s1`, `dense` (`s1_dense`), `s6`.
- Message counters: `emis` = sent, `recus` = received, `attendus` = expected receptions (one per message and per recipient), `perdus` = lost. Received counts are per recipient, so they can exceed sent counts when several stations listen.

## runs.csv

### Identification

| Column | Scen. | Meaning |
|---|---|---|
| `run_id` | all | Unique run identifier; links all tables |
| `campaign` | all | Campaign name |
| `campaign_date` | all | Campaign start, `YYYYMMDD_HHMM` |
| `cas` | all | Case (setting variant) within the campaign |
| `essai` | all | Run number within the case |
| `graine` | all | Random seed of the run |
| `scenario` | all | Scenario: `s1`, `s1_dense` or `s6` |
| `etiquette` | all | Run label used by the platform (equal to `run_id`) |
| `reseau` | all | Network model: `simu5g` (Simu5G radio) or `aucun` (no V2X, reference runs) |
| `code_commit` | all | Git commit of the platform code |
| `label_source` | all | How the label was obtained: read from `essais.csv`, or rebuilt from campaign, case and run number |
| `valide` | all | Run accepted by the campaign runner (always `True` in this dataset) |
| `motif` | none | Reason for discarding a run (empty: only valid runs are included) |

### Run conduct

| Column | Scen. | Meaning |
|---|---|---|
| `t0_simulation_s` | dense, s6 | Simulation clock value at the start of the run |
| `duree_s` | dense, s6 | Simulated duration of the run |
| `duree_reelle_s` | all | Wall-clock duration of the run |
| `depart_conforme` | dense, s6 | Vehicles started as specified by the scenario |
| `depart_verifie` | dense, s6 | The start condition was checked |
| `depart_decalage_s` | s1 | Offset between the starts of the two vehicles |
| `evenement_declenche` | dense, s6 | The scenario event was triggered |
| `t_evenement_s` | s6 | Time of the scenario event (pedestrian starts crossing) |
| `pas_sautes` | all | Simulation steps skipped by the platform |

### Safety outcome

| Column | Scen. | Meaning |
|---|---|---|
| `collision` | all | A collision occurred |
| `aucune_collision` | dense | No collision during the run |
| `collision_evitee` | dense, s6 | The collision was avoided |
| `t_collision_ms` | s6 | Time of the collision |
| `vitesse_impact_kmh` | s1, s6 | Speed at impact |
| `vitesse_relative_impact_kmh` | s1 | Relative speed of the two vehicles at impact |
| `distance_min_m` | s1, s6 | Minimum distance between the two actors during the run |
| `passage_dangereux` | dense, s6 | The vehicle passed close to the other actor without collision |
| `passage_ms` | s6 | Time at which the vehicle passed the crossing point |
| `vitesse_au_passage_kmh` | s6 | Vehicle speed when passing |
| `ecart_lateral_au_passage_m` | s6 | Lateral gap to the pedestrian when passing |
| `ecart_min_vehicules_m` | dense | Minimum gap between any two vehicles |
| `ecart_au_freinage_m` | s1 | Gap between the two vehicles when the emergency braking starts |
| `ecart_final_m` | s1 | Gap between the two vehicles at the end of the run |

### Decision and reaction

| Column | Scen. | Meaning |
|---|---|---|
| `freinage_decide` | dense, s6 | A braking decision was taken |
| `decision_ms` | s1, s6 | Time of the braking decision |
| `latence_alerte_ms` | s6 | Delay between the VAM that triggered the decision and the decision |
| `marge_a_la_decision_s` | s6 | Time margin remaining before the conflict point when the decision is taken |
| `arret_ms` | s6 | Time at which the vehicle is stopped |
| `distance_arret_a_la_ligne_m` | s6 | Distance to the crossing line when stopped (negative: stopped beyond the line) |
| `distance_a_la_ligne_m` | s6 | Distance to the crossing line when the event is triggered |
| `vitesse_au_declenchement_kmh` | s6 | Vehicle speed when the event is triggered |
| `ralentit_ms` | s1 | Time at which the following vehicle starts slowing down |
| `pieton_alerte` | dense, s6 | The pedestrian application raised an alert |
| `alerte_pieton_ms` | s6 | Time of the pedestrian alert |
| `pieton_arrete` | dense, s6 | The pedestrian stopped in reaction to the alert |

### V2X indicators seen by the ITS stations

| Column | Scen. | Meaning |
|---|---|---|
| `cam_emis`, `cam_recus` | dense, s6 | CAM sent and received |
| `cam_taux_reception` | all | CAM reception rate |
| `cam_delai_moyen_ms` | all | Mean CAM delivery delay |
| `cam_premier_apres_evenement_ms` | s6 | First CAM received after the event |
| `vam_emis`, `vam_recus` | s6 | VAM sent and received |
| `vam_taux_reception` | s6 | VAM reception rate |
| `vam_delai_moyen_ms` | s6 | Mean VAM delivery delay |
| `vam_premier_apres_evenement_ms` | s6 | First VAM received after the event |
| `denm_emis`, `denm_recus` | dense | DENM sent and received |
| `denm_taux_reception` | dense | DENM reception rate |
| `denm_delai_moyen_ms` | dense | Mean DENM delivery delay |
| `denm_evenements` | dense | Number of distinct DENM events |
| `denm_radio_perdus` | s1, dense | DENM lost on the radio link |
| `denm_emis_ms` | s1 | Time of the first DENM emission |
| `denm_repetitions` | s1 | Number of DENM repetitions |
| `denm_recu` | s1 | The DENM was received by the following vehicle |
| `denm_recu_ms` | s1 | Time of the first DENM reception |
| `denm_delai_radio_ms` | s1 | Radio delay of the received DENM |
| `denm_rang_emission_recue` | s1 | Rank of the emission that was received first (1 = original, >1 = a repetition) |

### Radio trace aggregates (Simu5G)

| Column | Scen. | Meaning |
|---|---|---|
| `radio_cam_emis`, `radio_cam_attendus`, `radio_cam_recus`, `radio_cam_perdus` | dense, s6 | CAM sent, expected receptions, received, lost |
| `radio_cam_delai_moyen_ms`, `radio_cam_delai_max_ms` | dense, s6 | Mean and maximum CAM radio delay |
| `radio_vam_emis`, `radio_vam_attendus`, `radio_vam_recus`, `radio_vam_perdus` | s6 | Same counters for VAM |
| `radio_vam_delai_moyen_ms`, `radio_vam_delai_max_ms` | s6 | Mean and maximum VAM radio delay |
| `radio_denm_emis`, `radio_denm_attendus`, `radio_denm_recus`, `radio_denm_perdus` | dense | Same counters for DENM |
| `radio_denm_delai_moyen_ms`, `radio_denm_delai_max_ms` | dense | Mean and maximum DENM radio delay |

### Co-simulation indicators (exchange with Simu5G)

| Column | Scen. | Meaning |
|---|---|---|
| `simu5g_pas` | dense, s6 | Number of exchange steps with Simu5G |
| `simu5g_pas_sautes` | dense, s6 | Exchange steps skipped |
| `simu5g_panne` | none | Simu5G failure (empty: no failure in the included runs) |
| `simu5g_debut_radio` | dense, s6 | When the radio exchange starts (`depart` = at vehicle start) |
| `simu5g_echange_moyen_ms` | dense, s6 | Mean wall-clock duration of one exchange |
| `simu5g_age_pos_moyen_ms`, `simu5g_age_pos_max_ms` | dense, s6 | Mean and maximum age of the positions used by Simu5G |
| `simu5g_age_pos_n` | dense, s6 | Number of position samples measured |
| `simu5g_age_pos_en_retard` | dense, s6 | Number of position samples counted as late |

### Load and scale (scenario `s1_dense` only)

| Column | Meaning |
|---|---|
| `nb_pas` | Number of simulation steps |
| `nb_vehicules` | Number of vehicles |
| `nb_stations` | Number of ITS stations |
| `nb_arrets` | Number of stops of the ego vehicle |
| `tous_arrives` | All vehicles reached their destination |
| `tous_roulent` | All vehicles moved during the run |
| `vitesse_simulation` | Ratio of simulated time to wall-clock time |
| `pas_reel_ms` | Mean wall-clock duration of one simulation step |
| `pas_suivis_pct` | Share of steps followed without being skipped |
| `charge_1min` | System load average over one minute |
| `coeurs` | Number of CPU cores of the host |
| `memoire_totale_go`, `memoire_utilisee_go` | Total and used memory of the host |

### Source files

| Column | Meaning |
|---|---|
| `file_summary`, `file_timeseries`, `file_messages`, `file_steps`, `file_contents` | Names of the original per-run files from which the tables were built (empty when the run has no V2X) |

## campaigns.csv

| Column | Meaning |
|---|---|
| `campaign` | Campaign name |
| `campaign_date` | Campaign start, `YYYYMMDD_HHMM` |
| `folder` | Campaign folder name |
| `runs_listed` | Runs listed by the campaign runner |
| `kept` | Whether the campaign is included in the dataset, and why not otherwise |
| `runs_kept` | Runs included in the dataset |
| `runs_valid` | Valid runs |
| `runs_discarded` | Runs discarded by the campaign runner |
| `code_commit` | Git commit of the platform code |
| `cases` | Cases of the campaign, separated by ` \| ` |

## timeseries_*.csv.gz

One row per simulation step and per run.

| Column | Meaning |
|---|---|
| `run_id` | Run identifier |
| `t_s` | Simulation time since the start of the run |
| `x_<actor>`, `y_<actor>` | Position of the actor in the CARLA map frame, in metres |
| `v_<actor>_ms` | Speed of the actor, in m/s |
| `dist_<a>_<b>_m` | Distance between the two actors |
| `ecart_min_m` | Minimum gap between vehicles at this step (`s1_dense`) |
| `freinage` | Braking in progress (`s1`) |
| `evenement` | Scenario event active (`s1_dense`, `s6`) |
| `nb_denm`, `nb_denm_recus` | Cumulated DENM sent and received (`s1`) |
| `nb_collisions` | Cumulated number of collisions |

Actors: `vehicule_A` (emitter) and `vehicule_B` (follower) in `s1`; `ego` and `vehicule_1` to `vehicule_38` in `s1_dense` (columns of absent vehicles are empty); `ego` and `pieton` (pedestrian) in `s6`.

## messages.csv.gz

One row per V2X message and per recipient.

| Column | Meaning |
|---|---|
| `run_id`, `scenario` | Run identifier and scenario |
| `id` | Message identifier; matches `id` in `message_contents.jsonl.gz` |
| `type` | Message type: `cam`, `denm` or `vam` |
| `source` | Sending actor |
| `destinataire` | Receiving actor |
| `t_emission_s` | Emission time |
| `taille_octets` | Message size in bytes |
| `recu` | Whether the message was received by this recipient |
| `delai_radio_ms` | Radio delay (empty if lost) |
| `t_reception_s` | Reception time (empty if lost) |
| `distance_m` | Distance between sender and recipient at emission |

## steps.csv.gz

One row per exchange step with Simu5G.

| Column | Meaning |
|---|---|
| `run_id`, `scenario` | Run identifier and scenario |
| `pas` | Step number |
| `t_demande_s` | Simulation time requested for this step |
| `messages_confies` | Messages handed to Simu5G at this step |
| `receptions_rendues` | Receptions returned by Simu5G at this step |
| `duree_echange_ms` | Wall-clock duration of the exchange |

## summaries.jsonl.gz

One JSON object per run. It holds the same indicators as `runs.csv`, plus:

- `v2x`: per message type, messages sent per actor and received per recipient (count, source, mean delay, first reception after the event);
- `indicateurs`: the scenario indicators with their measured value, target and verdict.

## message_contents.jsonl.gz

One JSON object per emitted message: `run_id`, `scenario`, `id` and `contenu`, the message content as built by the ITS station (header, generation time, station type, reference position, high-frequency container, and so on).

The fields `latitude` and `longitude` come from the synthetic georeference of the CARLA map: they are close to zero and are not real-world positions. `local_x`, `local_y` and `local_z` are the position in the CARLA map frame, in metres.
