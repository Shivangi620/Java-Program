# Java-Program
Java Practice Program
mport java.util.*;
public class areaofcuboid
{
    public static void main(String args[])
    {
        Scanner sc = new Scanner(System.in);
        double r ,h , area;
        double pie =3.14;
        r = sc.nextDouble();
        h = sc.nextDouble();
        area = 2* pie * r * (r + h);
        System.out.println("Total surface area of cylinder ="+area);


    }
}
