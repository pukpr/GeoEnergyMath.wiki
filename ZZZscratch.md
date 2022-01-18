-- dumps a binary parameter file based on size of file / 8 bytes per long float
with Text_IO;
with Direct_IO;

procedure Dump is
   type LF is array(1..103) of Long_Float;  -- 824 bytes
   package DIO is new Direct_IO(LF);
   F : DIO.File_Type;
   Data : LF;
begin
   DIO.Open(F, DIO.In_File, "enso_opt.exe.dert.parms");
   DIO.Read(F, Data);
   DIO.Close(F);
   for I in Data'Range loop
       Text_IO.Put_Line(Data(I)'Img);
   end loop;
end;




----------------------------------------------

procedure JULDAT(Y,M,D : in Integer;
                 H : in Long_Float;
                 TJD : out Long_Float) is

-- calculates Julian date for the given calendar date and time.
-- input calendar date : GREGORIAN
-- output : Julian date
-- (after Fliegel & Van Flandern)

   JD : Long_Float;

-- Y : year M : month number
-- D : day of month H : Greenwich hours
-- JD : Julian day number for day beginning at GREENWICH noon
-- on the given date
-- TJD = Julian date (output)

JD = D-32075+1461*(Y+4800+(M-14)/12)/4+367*(M-2-(M-14)/12*12)/12
 -3*((Y+4900+(M-14)/12)/100)/4

TJD = JD - 0.50 + H/240

end JULDAT;

procedure SIDEREAL(TJD,H,GST)

-- calculates the Greenwich sidereal time(in hours) at given UT(in TJD)
-- GST be expressed in radian(before return)

   real*8 TJD, H, GST, T

   T = (TJD - 24515450.0)/36525.0

   GST = 6.6973745583333 + (2400.05133690722

   + (2.5862222222E-5 - 1.7222E-9*T)*T)*T

GST = dmod(GST,24.0) + H

-- sidereal time conversion factor should not be multiplied to H again
-- for GST has been calculated at given epoch (not 0 hour UT of the day)

GST = 3.141592653589793/12.0*GST

   return

end
