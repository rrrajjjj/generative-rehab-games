## Objectives 
- Add variety and diversity into games 
- Meaningful themes help adherence - infer patient's hobbies and interests and align the game theme accordingly. 
- Non Negotiable: Exercises are grounded in rehabilitation literature. 
- Underlying game parameters are independent and directly align with clinical scores
    - Makes it easy to figure which exercises to assign based on cinical scores
    - DMs become proxy for the clinical score enabling continuous monitoring of the patient state and appropriate adaptation
- Monitor effectiveness of themes and exercises and adjust the games accordingly.  
- AI Coach: Guide patient through the session, do an end of session debrief, communicate relevant findings to the clinicians. Act as a bridge between patients and clinicians. 

## Plan 

- Underlying game mechanics are static and based on scientific rehabilitation principles 
    - define primitives that align with clinical score subdomains
    - define a grammar for combining the primitives. Example: we can combine gross movement and pinch by having an exercise where you have to move to an object and then pinch to grab vs using pinch as control independent of hand position (separate measures of performance so we can still have the DMs decoupled).

| Clinical subdomain (ARAT)           | Game primitive                                                          | In-game metric                               | Primary DM (0–1) | Difficulty knobs (engine)                                                  | Notes / evidence                                                                                                                     |
| ----------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------- | ---------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Pinch** (tip/key)                 | **Precision Pinch Targeting** — thumb–index control to acquire/transport a small target | target-hit rate within time window; endpoint error (px) | **DM₂**          | target radius px (inverse-linear to DM₂); required hold time; target speed | ARAT subtests separate pinch from grasp/grip; arranged by difficulty and sensitive to distal control. ([Shirley Ryan AbilityLab][1]) |
| **Grip** (power)                    | **Power Grip Transport** — “grab & carry” larger object requiring sustained closure     | success rate; average grip dwell; drops per minute      | DM₃              | object weight proxy (friction), carry distance, required dwell             | ARAT grip is distinct from pinch and grasp; progression by object size/shape. ([mahilab.rice.edu][2])                                |
| **Grasp** (gross prehension)        | **Gross Grasp Placement** — enveloping grasp, low precision, place into bin/zone        | success rate; time-to-place                             | DM₁              | bin opening size, spawn height, placement tolerance                        | ARAT grasp emphasizes whole-hand prehension vs fine pinch. ([Shirley Ryan AbilityLab][1])                                            |
| **Gross movement** (proximal reach) | **Shoulder Reach Band** — move the hand through a vertical/horizontal “band”            | path coverage %; max reach % of safe area               | DM₄              | band width/position, movement amplitude, tempo cues                        | ARAT gross movement items (e.g., hand to head/table) capture proximal control. ([Shirley Ryan AbilityLab][1])                        |

[1]: https://www.sralab.org/rehabilitation-measures/action-research-arm-test?utm_source=chatgpt.com "Action Research Arm Test | RehabMeasures Database"
[2]: https://mahilab.rice.edu/sites/default/files/page-files/Yozbatiran_ARAT_2007.pdf?utm_source=chatgpt.com "A Standardized Approach to Performing the Action ..."

| MoCA subdomain                      | Game primitive                                                         | Observable metric                                 | Primary DM (0–1) | Difficulty knobs                               | Notes / evidence                                                                                                                      |
| ----------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------- | ---------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Attention (sustained/selective)** | **Oddball Catch** — respond to rare targets among frequent distractors | d′ proxy: (hit rate – false alarm), ISI tolerance | DM₅              | target probability, ISI, distractor similarity | MoCA includes attention (serial 7s, vigilance). Attention load via event rate & distractor similarity. ([San Mateo County Health][1]) |
| **Inhibition (executive)**          | **Go/No-Go Catch** — act on GO, withhold on NOGO                       | accuracy; *commission errors* (primary)           | **DM₆**          | NoGo ratio, signal clarity, response window    | Go/No-Go is a standard inhibition assay; commission errors key. ([Frontiers][2])                                                      |
| **Working memory (n-back lite)**    | **1-Back Match** — act if current matches previous (visual category)   | sensitivity (A′), response time                   | DM₇              | match probability, feature similarity, ISI     | MoCA taps executive/working memory; WM load via maintenance + interference. ([San Mateo County Health][1])                            |
| **Visuospatial/executive**          | **Trail Segmenting** — guide hand along a path without exiting bounds  | path error %, completion time                     | DM₈              | path width/length/turn angles                  | MoCA visuospatial/executive (Trails B, clock) → path planning & control. ([San Mateo County Health][1])                               |

[1]: https://www.smchealth.org/sites/main/files/file-attachments/moca-instructions-english_2010.pdf?utm_source=chatgpt.com "moca-instructions-english_2010.pdf"
[2]: https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2017.00701/full?utm_source=chatgpt.com "Reporting and Interpreting Task Performance in Go/No-Go ..."


### What GenAI contributes 
- Exercise selection: Pick templates/epochs from DMs + rules. Game mechanics layer - example: 3 sets of pinch, followed by 3 sets of gross movement. 

- Level design: spawn times/positions/trial labels within schema. 

- Theme selection: Map patient interests → theme (cooking/gardening/music) and generate game tasks that fit the underlying exercise. Example: to train grip and gross movement for someone interested in cooking, the AI suggests assembling a salad by grabbing ingridients and moving them to a bowl. 

- Adaptive scheduling: Spaced-repetition across blocks (prioritize DMs trending down).

- AI coach: Session guidance + end summary (the agent prototype we already have). Communicate to caregiver and clinician if there are any relevant findings. 

- Asset freshness (future): Text to sprites. We can constantly adapt the tasks or add new elements to them through AI generated sprites based on patient's interests. 



# Relevant Literature
- Exergames improve performance (Pereira et.al. [2021](https://jneuroengrehab.biomedcentral.com/articles/10.1186/s12984-021-00853-z#:~:text=environments%20for%20stroke%20survivors%20to,to%20high%20treatment%20adherence%2C%20with))

- In a survey of 30 stroke outpatients, patients expressed a desire for more diverse and fun games in their rehab (Hung et.al. [2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4839901/))

- Incorporate meaningful themes: Patients are more engaged by game scenarios that relate to their life experiences or interests (for example, a gardening or cooking game if those were hobbies)

- EDIT system (Elderly and Disabled Impairment Training) by Catalá et al. ([2014](https://www.researchgate.net/publication/301954672_A_CBR-Based_Game_Recommender_for_Rehabilitation_Videogames_in_Social_Networks#:~:text=,)), which collected information about a patient’s disabilities and then recommended suitable rehabilitation video games from a library.


- González-González et al. ([2019](https://www.researchgate.net/publication/301954672_A_CBR-Based_Game_Recommender_for_Rehabilitation_Videogames_in_Social_Networks#:~:text=intelligent%20platform%20includes%20a%20recommender,for%20testing%20the%20recommender%20system)) introduced an “intelligent exergame” platform with a built-in recommender that analyzes the user’s history and performance data to select new gamified exercises tailored to their needs.

- GPT-4 can produce exercise programs that conform to general exercise science guidelines (e.g. they include warm-ups, progressive overload, safety advice), but they often lack the specificity and progression tailoring that an expert would provide (Puce et.al. [2025](https://www.mdpi.com/2076-3417/15/7/3497#:~:text=training%2C%20rehabilitation%2C%20cardiovascular%20exercise%2C%20and,A%20critical%20appraisal))