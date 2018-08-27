```js
////
// Benchmarking
// http://jsben.ch/

// Test 1 - Version 1
var string = "House(also called House, M.D.) was an American television medical drama that originally ran on the Fox network for eight seasons, from November 16, 2004 to May 21, 2012. The series' main character is Dr. Gregory House (Hugh Laurie), an unconventional, misanthropic medical genius who, despite his dependence on pain medication, leads a team of diagnosticians at the fictional Princeton–Plainsboro Teaching Hospital (PPTH) in New Jersey. The series' premise originated with Paul Attanasio, while David Shore, who is credited as creator, was primarily responsible for the conception of the title character. The series' executive producers included Shore, Attanasio, Attanasio's business partner Katie Jacobs, and film director Bryan Singer. It was filmed largely in a neighborhood and business district in Los Angeles County's Westside called Century City. House often clashes with his fellow physicians, including his own diagnostic team, because many of his hypotheses about patients' illnesses are based on subtle or controversial insights. His flouting of hospital rules and procedures frequently leads him into conflict with his boss, hospital administrator and Dean of Medicine Dr. Lisa Cuddy (Lisa Edelstein). House's only true friend is Dr. James Wilson (Robert Sean Leonard), head of the Department of Oncology. During the first three seasons, House's diagnostic team consists of Dr. Robert Chase (Jesse Spencer), Dr. Allison Cameron (Jennifer Morrison), and Dr. Eric Foreman (Omar Epps). At the end of the third season, this team disbands. Rejoined by Foreman, House gradually selects three new team members: Dr. Remy Thirteen Hadley (Olivia Wilde), Dr. Chris Taub (Peter Jacobson), and Dr. Lawrence Kutner (Kal Penn). Meanwhile, Chase and Cameron continue to appear in different roles at the hospital. Kutner dies late in season five; early in season six, Cameron departs the hospital, and Chase returns to the diagnostic team. Thirteen takes a leave of absence for most of season seven, and her position is filled by medical student Martha M. Masters (Amber Tamblyn). Cuddy and Masters depart before season eight; Foreman becomes the new Dean of Medicine, while Dr. Jessica Adams (Odette Annable) and Dr. Chi Park (Charlyne Yi) join House's team. House was among the top 10 series in the United States from its second through fourth seasons. Distributed to 66 countries, House was the most-watched television program in the world in 2008.[2] The show received numerous awards, including five Primetime Emmy Awards, two Golden Globe Awards, a Peabody Award, and nine People's Choice Awards. On February 8, 2012, Fox announced that the eighth season, then in progress, would be its last.[3] The series finale aired on May 21, 2012, following an hour-long retrospective.";
var word = 'house';
var regexp = new RegExp('\\b([\\w-]*' + word[0] + ')' + word.slice(1, -1) + '(' + word.slice(-1) + ')[\\w-]*\\b', 'gi' );
var preserveFirst = true;
var preserveLast = true;
var censorCharacter = '*';
var censorFixedLength = 0;

function censorReplace(strMatchingString, strFirstLetter, strLastLetter) {
  var censoredString = '';

  if (censorFixedLength > 0) {
    if (preserveFirst && preserveLast) {
      censoredString = strFirstLetter + censorCharacter.repeat((censorFixedLength - 2)) + strLastLetter;
    } else if (preserveFirst) {
      censoredString = strFirstLetter + censorCharacter.repeat((censorFixedLength - 1));
    } else if (preserveLast) {
      censoredString = censorCharacter.repeat((censorFixedLength - 1)) + strLastLetter;
    } else {
      censoredString = censorCharacter.repeat(censorFixedLength);
    }
  } else {
    if (preserveFirst && preserveLast) {
      censoredString = strFirstLetter + censorCharacter.repeat((strMatchingString.length - 2)) + strLastLetter;
    } else if (preserveFirst) {
      censoredString = strFirstLetter + censorCharacter.repeat((strMatchingString.length - 1));
    } else if (preserveLast) {
      censoredString = censorCharacter.repeat((strMatchingString.length - 1)) + strLastLetter;
    } else {
      censoredString = censorCharacter.repeat(strMatchingString.length); // done
    }
  }

  return censoredString;
}

var string = string.replace(regexp, censorReplace);


// Test 1 - Version 2
var string = "House(also called House, M.D.) was an American television medical drama that originally ran on the Fox network for eight seasons, from November 16, 2004 to May 21, 2012. The series' main character is Dr. Gregory House (Hugh Laurie), an unconventional, misanthropic medical genius who, despite his dependence on pain medication, leads a team of diagnosticians at the fictional Princeton–Plainsboro Teaching Hospital (PPTH) in New Jersey. The series' premise originated with Paul Attanasio, while David Shore, who is credited as creator, was primarily responsible for the conception of the title character. The series' executive producers included Shore, Attanasio, Attanasio's business partner Katie Jacobs, and film director Bryan Singer. It was filmed largely in a neighborhood and business district in Los Angeles County's Westside called Century City. House often clashes with his fellow physicians, including his own diagnostic team, because many of his hypotheses about patients' illnesses are based on subtle or controversial insights. His flouting of hospital rules and procedures frequently leads him into conflict with his boss, hospital administrator and Dean of Medicine Dr. Lisa Cuddy (Lisa Edelstein). House's only true friend is Dr. James Wilson (Robert Sean Leonard), head of the Department of Oncology. During the first three seasons, House's diagnostic team consists of Dr. Robert Chase (Jesse Spencer), Dr. Allison Cameron (Jennifer Morrison), and Dr. Eric Foreman (Omar Epps). At the end of the third season, this team disbands. Rejoined by Foreman, House gradually selects three new team members: Dr. Remy Thirteen Hadley (Olivia Wilde), Dr. Chris Taub (Peter Jacobson), and Dr. Lawrence Kutner (Kal Penn). Meanwhile, Chase and Cameron continue to appear in different roles at the hospital. Kutner dies late in season five; early in season six, Cameron departs the hospital, and Chase returns to the diagnostic team. Thirteen takes a leave of absence for most of season seven, and her position is filled by medical student Martha M. Masters (Amber Tamblyn). Cuddy and Masters depart before season eight; Foreman becomes the new Dean of Medicine, while Dr. Jessica Adams (Odette Annable) and Dr. Chi Park (Charlyne Yi) join House's team. House was among the top 10 series in the United States from its second through fourth seasons. Distributed to 66 countries, House was the most-watched television program in the world in 2008.[2] The show received numerous awards, including five Primetime Emmy Awards, two Golden Globe Awards, a Peabody Award, and nine People's Choice Awards. On February 8, 2012, Fox announced that the eighth season, then in progress, would be its last.[3] The series finale aired on May 21, 2012, following an hour-long retrospective.";
var word = 'house';
var regexp = new RegExp(new RegExp('\\b([\\w-]*' + word[0] + ')' + word.slice(1) + '[\\w-]*\\b', 'gi' ));
var preserveFirst = true;
var preserveLast = true;
var censorCharacter = '*';
var censorFixedLength = 0;

function censorReplace(strMatchingString, strFirstLetter) {
  var censoredString = '';

  if (censorFixedLength > 0) {
    if (preserveFirst && preserveLast) {
      censoredString = strFirstLetter + censorCharacter.repeat((censorFixedLength - 2)) + strMatchingString.slice(-1);
    } else if (preserveFirst) {
      censoredString = strFirstLetter + censorCharacter.repeat((censorFixedLength - 1));
    } else if (preserveLast) {
      censoredString = censorCharacter.repeat((censorFixedLength - 1)) + strMatchingString.slice(-1);
    } else {
      censoredString = censorCharacter.repeat(censorFixedLength);
    }
  } else {
    if (preserveFirst && preserveLast) {
      censoredString = strFirstLetter + censorCharacter.repeat((strMatchingString.length - 2)) + strMatchingString.slice(-1);
    } else if (preserveFirst) {
      censoredString = strFirstLetter + censorCharacter.repeat((strMatchingString.length - 1));
    } else if (preserveLast) {
      censoredString = censorCharacter.repeat((strMatchingString.length - 1)) + strMatchingString.slice(-1);
    } else {
      censoredString = censorCharacter.repeat(strMatchingString.length); // done
    }
  }

  return censoredString;
}

var string = string.replace(regexp, censorReplace);
```