        auto_msg, t_auto = self.fuentes[AUTO]
        quiere_avanzar = (auto_msg is not None and t - t_auto <= self.source_timeout
                          and auto_msg.linear.x > 0.0)
        if (self.manual_on_obstacle and armada and self.modo == AUTO
                and self.obstaculo and quiere_avanzar):