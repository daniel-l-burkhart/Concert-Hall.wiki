Welcome to the Concert-Hall wiki!

## Objectives ##

• Learn to model shared resources.

• edu.westga.concert.application

– Contain the main method which begins all threads, waits for all of the seats to be taken, then sends a stop signal to each of the threads.

• edu.westga.concert.model

– ConcertHall(int seats): initializes “seats” open seats.

∗ public boolean claimSeat(int seat): Attempts to reserve seat. First, you must read the status of the seat. Then the program must wait 5 milliseconds. Then you must continue with the transaction. If the seat is currently taken, notify the customer that the seat is taken by returning false.

∗ public ArrayList<Integer> getOpenSeats(): Returns an ArrayList of Integers, where each element references an open seat at the time of the method call.

– Terminal(ConcertHall concertHall) implements Runnable: initializes the concertHall and sets a keepWorking boolean to true.

∗ public void run(): while keepWorking is true, every 0.5 seconds, a call is made to this.concertHall.getOpenSeats(). One seat is randomly selected and will be attempted to claim using this.concertHall.claimSeat(int seat). If the claim was successful, say that the claim was successful. If the claim was not successful, say that the seat was already taken.

∗ public void stop(): stops the thread by setting keepWorking to false