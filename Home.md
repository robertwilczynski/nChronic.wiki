Examples of usage of NChronic can be found  [ in the stackoverflow answer.](http://stackoverflow.com/questions/14583285/clever-way-to-parse-dates-c-sharp/25588407#25588407)
or [in original chronic library](https://github.com/mojombo/chronic)

The simplest code can be done like
  
        private static DateTime? ParseDate(string dateString)
        {   
            var parser = new Chronic.Parser();
            if (dateString.IsNullOrEmpty()) return null;
            Span parsedObj = parser.Parse(dateString);
            if (parsedObj==null) return null;
            DateTime? parsedDateTime = parsedObj.Start;
            return parsedDateTime;
        }

