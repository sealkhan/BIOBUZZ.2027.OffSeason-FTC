
package org.firstinspires.ftc.teamcode;

import com.qualcomm.robotcore.eventloop.opmode.Autonomous;

// TODO: TEST MOVEMENT TIMES ON FIELD!

@Autonomous(name = "8 ball auto", group = "Autonomous")

public class EightBallAuto extends Hardware {

    @Override
    public void runOpMode() throws InterruptedException {

        initHardware();
        stopAll();

        waitForStart();

        if (isStopRequested()) {
            return;
        }
        rotateBot(-0.15);
        sleep(1000); // ESTIMATE - needs testing // TODO FIX
        stopMoving();

        // STEP 1: Start flywheel
        shooter.setPower(0.7); // ESTIMATE - needs testing // TODO FIX
        sleep(3000); // ESTIMATE - needs testing // TODO FIX

        // STEP 2: Start mid spinner
        midSpin.setPower(0.5); // ESTIMATE - needs testing // TODO FIX


        // Keep both running for 6 seconds
        sleep(7000); // ESTIMATE - needs testing // TODO FIX

        // STEP 3: Turn off shooting mechanisms
        shooter.setPower(0);
        midSpin.setPower(0);

        sleep(500);

        //change this code for angle



        //change this code for angle
        rotateBot(0.15);
        sleep(1000); // ESTIMATE - needs testing // TODO FIX
        stopMoving();

        rotateBot(0.5);
        sleep(1000); // ESTIMATE - needs testing // TODO FIX
        stopMoving();


        // STEP 5: Move forward toward balls
        intake.setPower(1);
        moveY(0.7);
        sleep(1200); // ESTIMATE - needs testing // TODO FIX
        stopMoving();



        intake.setPower(0);
        shooter.setPower(0.7); // ESTIMATE - needs testing // TODO FIX
        moveY(0.7);
        sleep(1200); // ESTIMATE - needs testing // TODO FIX
        stopMoving();

        rotateBot(-0.5);
        sleep(1000); // ESTIMATE - needs testing // TODO FIX
        stopMoving();

        sleep(300);

        rotateBot(-0.15);
        sleep(1000); // ESTIMATE - needs testing // TODO FIX
        stopMoving();


        // STEP 2: Start mid spinner
        midSpin.setPower(0.5); // ESTIMATE - needs testing // TODO FIX


        // Keep both running for 7 seconds
        sleep(7000); // ESTIMATE - needs testing // TODO FIX

        // STEP 3: Turn off shooting mechanisms
        shooter.setPower(0);
        midSpin.setPower(0);

        sleep(500);

        rotateBot(0.15);
        sleep(1000); // ESTIMATE - needs testing // TODO FIX
        stopMoving();

        // STEP 5: Move forward toward hive
        moveY(0.8);
        sleep(1500); // ESTIMATE - needs testing // TODO FIX
        stopMoving();

        moveY(0.5);
        sleep(1000); // ESTIMATE - needs testing // TODO FIX
        stopMoving();

        // STOP EVERYTHING
        stopAll();

        telemetry.addLine("8 ball auto Complete");
        telemetry.update();
    }
}
