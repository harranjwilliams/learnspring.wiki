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
