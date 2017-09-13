This code I found was produced by Chris Reeves (A2X Capital LLC)
It shows how to query AAPL data with a date range from a start date (4/27/2010) to an end date (4/27/2017)
You can find the original code [here](https://github.com/creeveshft/matlabfunctions/blob/master/GetHistoricGoogle.m).  Matlab was used to get the data

    function [ data ] = GetHistoricGoogle( symbol,startDate,endDate ) 
        startDateNum = datenum(startDate);
        endDateNum = datenum(endDate);
        startDateStr = datestr(startDateNum,'mmm dd, yyyy');
        endDateStr = datestr(endDateNum,'mmm dd, yyyy');

        url = strcat('http://www.google.com/finance/historicalq=',symbol,'&startdate=',startDateStr,'&enddate=',endDateStr,'&output=csv');
        url = strrep(url,' ','%20');
        response = urlread(url);
        data = textscan(response,'%s %f %f %f %f %f','delimiter',',','HeaderLines',1);
    end 

1. Creates a function that accepts a symbol, a start date and an end date.  The dates are strings 'dd/mm/yyyy'
2. **datenum** returns a serial date number.  That number represents the whole and fractional number of days from a fixed, preset date (January 0, 0000) in the proleptic ISO calendar
3. **datestr** does something with the string _(not yet verified)_
4. **strcat** looks like it creates a url _(not yet verified)_
5. **strrep** might take the url and add something to the url _(not yet verified)_
6. **urlread** makes a call to the url and gets a response _(not yet verified)_
7. **textscan** takes the response and formats it into some data _(not yet verified)_
