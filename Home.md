<?php
    // Создаем соединение
    $conn = new mysqli("localhost", "root", "toor", "test");

    if (isset($_GET["avtor_id"])) {
        $query = "SELECT K.* ".
                 "FROM   kniga K ".
                 "JOIN   Kniga_avtor KA ON K.id = KA.kniga_id ".
                 "WHERE  KA.avtor_id = ?";

        // пример когда не подходит
        $query = "SELECT * FROM A JOIN AB ON A.id = AB.a_id JOIN B ON B.id = AB.b_id WHERE A.napravlenie = ?"
        
        $stmt = $mysqli->prepare($query);
        $stmt->bind_param("i", $avtor_id);
        $avtor_id = $_GET["avtor_id"];

        $result = $stmt->execute();
    }
    elseif (isset($_GET["nazvanie"])) {
        $query = "SELECT * ".
                 "FROM   kniga K ".
                 "WHERE  K.nazvanie = ?";

        $stmt = $mysqli->prepare($query);
        $stmt->bind_param("s", $nazvanie);
        $nazvanie = $_GET["nazvanie"];

        $result = $stmt->execute();
    }
    else {
        $result = $conn->query("SELECT * FROM kniga");
    }
?>

    <form method="GET">
        Avtor ID: <input name="avtor_id" type="number">
        <input type="submit">
    </form>

    <form method="GET">
        Kniga's Nazvanie: <input name="nazvanie" type="text">
        <input type="submit">
    </form>


<?php
    $total_cena = 0;

    if ($result->num_rows > 0):
        while ($row = $result->fetch_assoc()):
            $total_cena += $row["cena"];
?>
            <tr>
                <td style="color: <?php echo $row["cvet"]  ?>">  <?= $row["nazvanie"] ?>    </td>
                <td>  <?= $row["god"] ?>    </td>
                <td>  <?= $row["stranica"] ?>        </td>
                <td>  <?= $row["cena"] ?>   </td>
            </tr>

            <p>Total price: <?= $total_cena ?> </p>

        <?php endwhile; ?>
    <?php else: ?>
        <p>соответствующее сообщение об ошибке</p>
    <?php endif; ?>
