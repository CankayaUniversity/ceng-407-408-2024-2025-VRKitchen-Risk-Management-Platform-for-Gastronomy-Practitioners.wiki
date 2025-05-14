# 1. Test Results

| **TC ID** | **Requirements** | **Priority** | **Explanation** | **Result** |
| --- | --- | --- | --- | --- |
| AI.REC.01 | 3.2.2.7, 3.2.2.8 | H   | User said 'What’s the next step?' and the system correctly read out the next recipe step. | Pass |
| AI.REC.02 | 3.2.2.7, 3.2.2.8 | M   | User asked 'Repeat that step', and the system replayed the last instruction. | Pass |
| AI.REC.03 | 3.2.2.7, 3.2.2.8 | M   | User gave voice input during ongoing AI speech, and the system queued the new input properly. | Pass |
| AI.REC.04 | 3.2.2.7, 3.2.2.8 | L   | System received unclear voice input and prompted the user for clarification. | Pass |
| AI.REC.05 | 3.2.2.7, 3.2.2.8 | H   | User sent a “Step Done” query step, and AI confirmed before jumping ahead. | Pass |
| AI.HAZ.01 | 3.2.2.7, 3.2.2.8 | H   | Fire started in the kitchen, and the AI instructed the user to locate and use the extinguisher. | Pass |
| AI.HAZ.02 | 3.2.2.7, 3.2.2.8 | H   | Cross-contamination event occured and the AI warned the user with corrective steps. | Pass |
| AI.QUE.01 | 3.2.2.7, 3.2.2.8 | M   | User asked 'What is this tool used for?' and received the correct explanation. | Pass |
| AI.QUE.02 | 3.2.2.7, 3.2.2.8 | M   | User said 'Help me', and the system offered safety instructions and suggestions. | Pass |
| GUI.SCN.01 | 3.2.2.1 | H   | User moved freely across different kitchen zones and scenes using teleport or analog movement. | Pass |
| GUI.SCN.02 | 3.2.2.1 | M   | Kitchen environment loaded successfully and the user spawn point was positioned correctly. | Pass |
| GUI.OBJ.01 | 3.2.2.1 | H   | User opened a cabinet door, retrieved a pan, and closed the door. | Pass |
| GUI.OBJ.02 | 3.2.2.1 | H   | User placed a pan on the stove and activated the stove burner with a knob. | Pass |
| GUI.OBJ.03 | 3.2.2.1 | M   | User grabbed a knife, cut an ingredient, and dropped the item in a pot. | Pass |
| GUI.TSK.01 | 3.2.2.1 | H   | User sliced a vegetable with a knife and saw the sliced parts separate accurately. | Pass |
| GUI.TSK.02 | 3.2.2.1 | M   | User placed an ingredient into a pan and heard a sizzling sound indicating cooking. | Pass |
| GUI.TSK.03 | 3.2.2.1 | M   | Ingredients changed visual state (e.g., color, texture) after being cooked for a set time. | Pass |
| GUI.TSK.04 | 3.2.2.1 | L   | Ingredient overcooked or burnt if left in the cooking appliance too long. | Pass |
| RM.FIRE.01 | 3.2.2.2, 3.2.2.3, 3.2.2.4 | H   | User left a pan on high heat, and a fire started.<br><br>System provided a visual alert and AI instructed the user to use the extinguisher. | Pass |
| RM.FIRE.02 | 3.2.2.2, 3.2.2.3, 3.2.2.4 | M   | User used the fire extinguisher with the instructions in real time given by the AI. | Pass |
| RM.FIRE.03 | 3.2.2.2, 3.2.2.3, 3.2.2.4 | L   | AI gave post-fire instructions, including checking other appliances and reporting the incident. | Pass |
| RM.CONT.01 | 3.2.2.2, 3.2.2.3, 3.2.2.4 | H   | User used the wrong surface for raw chicken and vegetables.<br><br>System detected risk and triggered a contamination warning through AI. | Pass |
| RM.CONT.02 | 3.2.2.2, 3.2.2.3, 3.2.2.4 | L   | System highlighted safe vs. unsafe ingredient zones when the user attempted to mix raw and cooked items. | Pass |

# 2. Summary of Test Results

All of the test cases have been executed and evaluated.

| **Priority** | **Number of TCs** | **Executed** | **Passed** |
| --- | --- | --- | --- |
| High | 10 | 10  | 10 |
| Medium | 9 | 9   | 9 |
| Low | 4 | 4   | 4 |
| Total | 23 | 23   | 23 |

# 3. Exit Criteria

| **Criteria** | **Result** | 
| --- | --- | 
| %100 of the test cases are executed| Met | 
| %95 of the test cases are passed | Met |
| All High (H) and Medium (M) priorities of test cases passed | Met | 