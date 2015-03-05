CSV files are saved under a results directory with the id of the user from the database (this is just a number that increments starting).

Some terminology

Problem id is a number referring to the number of problems on the page (currently only 1).

Option (or optn) is a choice between the first or second product.

The order is always product A then B. 

General order of each line in the results CSV file can be seen from the order in which data is appended to each line in the CSV file:

    $str .= $demographics;
    $str .= createChoiceString($cxn, $row);
    ...
    $str .= createSampleString($cxn, $id, $problemId);
    $str .= createConfidenceIntervalString($cxn, $id, $problemId);
    $str .= createSliderString($cxn, $id, $problemId);
    $str .= createOriginalValuesString($cxn, $id, $problemId);
    $str .= createFormatsShownString($cxn, $id, $problemId);
    $str .= createExperienceValuesString($cxn, $id, $problemId);
    $str .= createSimultaneousValuesString($cxn, $id, $problemId);
    $str .= createAttentionCheckString($cxn, $id, $problemId);

The exact order of the unique sections is:

    demographics
    $str .= "$row[id],";
    $str .= "$row[mid],";
    $str .= "$row[male],";
    $str .= "$row[age],";
    $str .= "$row[education],";
    $str .= "$row[employment],";
    $str .= "$row[marital],";
    $str .= "$row[income],";
    choice
    $str .= "$row[problem_id],";
    $str .= "$row[chose_risky],";
    $str .= "$row[choice_strength],";
    $str .= "$row[friend_recommendation],";
    $str .= "$row[why],";
    confidence interval
    $str .= "$row[optn],";
    $str .= "$row[lower],";
    $str .= "$row[best],";
    $str .= "$row[upper],";
    formats shown
    $str .= "$row[average_shown],";
    $str .= "$row[description_shown],";
    $str .= "$row[description_random],";
    $str .= "$row[frequency_shown],";
    $str .= "$row[frequency_random],";
    $str .= "$row[distribution_shown],";
    $str .= "$row[distribution_random],";
    $str .= "$row[wordcloud_shown],";
    $str .= "$row[simultaneous_shown],";
    $str .= "$row[simultaneous_random],";
    $str .= "$row[experience_shown],";
    $str .= "$row[experience_random],";


For the remaining sections, we just have numbers. So for the slider section, 10 numbers, from 1-10, numbers for each slider option, first 10 for product A then product B. Same goes for the Original values (these are the values as they would have appeared given no randomisation, i.e. taken straight from the input CSV file). The ExperienceValues are the values that were shown in the experience format, in the order that the participant experienced them. The Simultaneous values are the values as the participant experienced them.

Finally the formats shown. If a format was shown, it will be a 1. If it was random, it should also be a 1, otherwise 0.