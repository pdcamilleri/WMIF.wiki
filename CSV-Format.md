    The format of each csv file:
    
    demographics data
    
    $demographics = getDemographicData($cxn, $id);
    $str .= createChoiceString($cxn, $row);
    $str .= createSampleString($cxn, $id, $problemId);
    $str .= createConfidenceIntervalString($cxn, $id, $problemId);
    $str .= createSliderString($cxn, $id, $problemId);
    $str .= createOriginalValuesString($cxn, $id, $problemId);
    $str .= createFormatsShownString($cxn, $id, $problemId);
    $str .= createExperienceValuesString($cxn, $id, $problemId);
    $str .= createSimultaneousValuesString($cxn, $id, $problemId);
    $str .= createAttentionCheckString($cxn, $id, $problemId);
    $str .= "\n";
    
    id - id used by the database, increments from 1..., is uniqe
    mid - id given to the user online
    male - 1 if they are male, 0 if they are female
    age - age
    education - 1 up to ...
    employment - 1 up to
    marital - 1 up to 
    income - 1 up to 
    
    problem_id - 1 up to the number of lines in the input csv file. 1 for the first problem the user plays, 2 for the next, etc...
    chose_risky - the output of the choice they make (the two buttons) after the exploration phase. 1 if they chose the risky option, 0 for safe option (check)
    choice strength - what radio button they chose for "how strongly do you feel about this choice", 1 = strong disagree ... 7 strongly agree
    friend recommendation, the "how likely are you to recommend to a friend" thing 1 = strongly disagree, 7 = strongly agree
    why - some text that explains why they made their choice.
    
    number of samples for option a - how many samples were selected for the first problem.
    number of samples for option b - how many samples were selected for the second problem.
    
    
    confidence interval lower - obvious
    confidence interval best - obvious
    confidence interval upper - obvious
    
    slider a value for 1 - 
    slider a value for 2 - 
    slider a value for 3 - 
    slider a value for 4 - 
    slider a value for 5 - 
    slider a value for 6 - 
    slider a value for 7 - 
    slider a value for 8 - 
    slider a value for 9 - 
    slider a value for 10 - 
    
    
    slider b value for 1 - 
    slider b value for 2 - 
    slider b value for 3 - 
    slider b value for 4 - 
    slider b value for 5 - 
    slider b value for 6 - 
    slider b value for 7 - 
    slider b value for 8 - 
    slider b value for 9 - 
    slider b value for 10 - 
    
    values taken from the input file for option a - there should be the same number of entries here as samples that were specified for option a. these are just the numbers that were used.
    values taken from the input file for option b- there should be the same number of entries here as samples that were specified for option b. these are just the numbers that were used.
    
    average shown - 1 if this format was shown, 0 if not
    description shown - 1 if shown
    description random - 1 if random, 0 if not
    frequency shown - 
    frequency random -
    distribution shown - 
    distribution random -
    wordcloud shown -
    simultaneous shown -
    simultaneous random -
    experience shown -
    experience random -
    is switched - 1 if the two formats were switched when presented to the participant, compared to how they appeared in the input file
    
    variable again corresponding to the number of samples specified for the experience condition option a
    variable again corresponding to the number of samples specified for the experience condition option b
    
    
    variable again corresponding to the number of samples specified for the simultaneous condition option a
    
    variable again corresponding to the number of samples specified for the simultaneous condition option b
    
    attention format - whether or not they correctly answered the attention check question on the correct format. 1 = correct, 0 = incorrect.
    attention samples - whether or not they correctly answered the question on the correct number of samples they were presented with. 1 = correct, 0 = incorrect
    
    
    
    
    
    
